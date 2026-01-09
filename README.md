# Ansible Role: Proxmox Install

Роль для установки и настройки Proxmox VE на физическом сервере Bindki-backup.

## Описание

Эта роль устанавливает Proxmox Virtual Environment (VE) на Debian-based систему. 
Роль может использовать существующие официальные роли из Ansible Galaxy или содержать собственную реализацию.

**Обновлено: январь 2026**

## Актуальные версии Proxmox VE (2026)

### Proxmox VE 9.1 (последняя версия, ноябрь 2025)
- **Требования:** Debian 13 "Trixie" (обязательно)
- **Ядро:** Linux 6.17.2
- **Компоненты:** QEMU 10.1.2, LXC 6.0.5, ZFS 2.3.4, Ceph Squid 19.2.3
- **Нововведения:**
  - Поддержка OCI-образов для LXC-контейнеров
  - Улучшения в SDN (Software-Defined Networking)
  - Обновлённое ядро Linux 6.17.2

### Proxmox VE 8.x (для Debian 12)
- **Требования:** Debian 12 "bookworm" (совместимо)
- **Ядро:** Linux 6.2-6.5
- **Статус:** Стабильная версия, рекомендуется для Debian 12

## Требования

### Для Proxmox VE 8.x
- Debian 12 (bookworm) или совместимая система
- Минимум 64GB RAM (сервер Bindki-backup имеет 64GB)
- Доступ root через SSH
- Ansible >= 2.9

### Для Proxmox VE 9.x
- **Деbian 13 (Trixie)** - обязательно!
- Минимум 64GB RAM
- Доступ root через SSH
- Ansible >= 2.9

**ВАЖНО:** Сервер Bindki-backup работает на Debian 12, поэтому для него подходит только Proxmox VE 8.x. Для установки Proxmox VE 9.x сначала необходимо обновить систему до Debian 13.

## Зависимости

Роль использует или может использовать следующие роли из Ansible Galaxy:

- **lae.proxmox** - основная роль для установки Proxmox VE
- **community.general** - коллекция с модулями для работы с Proxmox API

## Переменные роли

См. `defaults/main.yml` для всех доступных переменных и их значений по умолчанию.

### Основные переменные

```yaml
# Версия Proxmox
# ВАЖНО: Proxmox VE 9.x требует Debian 13 "Trixie"
# Для Debian 12 используйте версию "8"
proxmox_version: "8"  # или "9" (только для Debian 13)
proxmox_repo: "no-subscription"  # или "enterprise"

# Настройки репозитория
proxmox_subscription: false

# Настройки кластера
proxmox_cluster_enabled: false
proxmox_cluster_name: "pve-cluster"

# Настройки PCI passthrough (для виртуализации)
proxmox_pci_passthrough: true

# Настройки ядра
# Для Proxmox VE 8: pve-kernel-6.5 (последняя стабильная)
# Для Proxmox VE 9: pve-kernel-6.17 (только для Debian 13)
proxmox_kernel: "pve-kernel-6.5"
```

## Использование

### Пример плейбука

```yaml
- hosts: bindki-backup
  become: true
  vars:
    proxmox_version: "8"
    proxmox_repo: "no-subscription"
    proxmox_cluster_enabled: false
    proxmox_pci_passthrough: true
  roles:
    - proxmox-install
```

### Использование с официальной ролью lae.proxmox

Если используется официальная роль, измените плейбук:

```yaml
- hosts: bindki-backup
  become: true
  roles:
    - role: lae.proxmox
      vars:
        pve_cluster_enabled: false
        pve_version: "8"
        pve_subscription: false
        pve_repo: "no-subscription"
        pve_pci_passthrough: true
```

## Структура роли

```
proxmox-install/
├── README.md           # Этот файл
├── defaults/           # Переменные по умолчанию
│   └── main.yml
├── vars/               # Переменные роли
│   └── main.yml
├── tasks/              # Основные задачи
│   └── main.yml
├── handlers/           # Обработчики событий
│   └── main.yml
├── templates/          # Шаблоны конфигурации
├── files/              # Статические файлы
└── meta/               # Метаданные роли
    └── main.yml
```

## Целевой сервер

- **Hostname:** Bindki-backup
- **IP:** 65.109.91.170
- **SSH алиас:** bindki-backup
- **ОС:** Debian 12 (bookworm)
- **Железо:** 
  - CPU: AMD Ryzen 5 3600 (6 ядер, 12 потоков)
  - RAM: 64 GB
  - Диски: 2x NVMe SSD 476.9 GB (RAID 1)

## Процесс установки

1. Подготовка системы (обновление, установка зависимостей)
2. Добавление репозитория Proxmox
3. Установка пакетов Proxmox VE
4. Настройка репозиториев
5. Настройка PCI passthrough (если необходимо)
6. Настройка сети (опционально)
7. Перезагрузка системы

## Примечания

- После установки Proxmox потребуется перезагрузка системы
- После перезагрузки Proxmox будет доступен по адресу: `https://65.109.91.170:8006`
- По умолчанию используется репозиторий "no-subscription"
- Для production рекомендуется использовать enterprise репозиторий с подпиской

## Совместимость версий (2026)

| Proxmox VE | Debian | Ядро Linux | Статус |
|-----------|--------|------------|--------|
| 9.1       | 13 (Trixie) | 6.17.2 | Последняя версия (ноябрь 2025) |
| 9.0       | 13 (Trixie) | 6.14.8 | Стабильная |
| 8.x       | 12 (bookworm) | 6.2-6.5 | Стабильная, для текущего сервера |
| 7.x       | 11 (bullseye) | 5.x | Устаревшая |

**Рекомендация для сервера Bindki-backup (Debian 12):**
- Используйте **Proxmox VE 8.x** (стабильная и совместимая версия)
- Для обновления до Proxmox VE 9.x сначала обновите систему до Debian 13

## Обновление до Proxmox VE 9.x

Если вы хотите использовать Proxmox VE 9.x:

1. Сначала обновите Debian 12 до Debian 13:
   ```bash
   # ВНИМАНИЕ: Это требует тщательной подготовки и резервного копирования!
   # См. официальную документацию Debian по обновлению
   ```

2. Затем установите Proxmox VE 9:
   ```yaml
   proxmox_version: "9"
   proxmox_kernel: "pve-kernel-6.17"
   ```

## Лицензия

ISC License

## Автор

Koshelek
