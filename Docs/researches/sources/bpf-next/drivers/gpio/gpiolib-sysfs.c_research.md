# Research: sources/bpf-next/drivers/gpio/gpiolib-sysfs.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-sysfs.c`
Purpose: sysfs GPIO exposure, both modern per-chip export interface and legacy `/sys/class/gpio/gpioN` compatibility when configured.

Important symbols/configuration:
- Export/unexport core: `gpiod_export()`, `gpiod_unexport()`, `gpiod_export_link()`.
- Chip sysfs registration: `gpiochip_sysfs_register()`, `gpiochip_sysfs_unregister()`, class init in `gpiolib_sysfs_init()`.
- Per-line sysfs state: `struct gpiod_data`; per-chip sysfs state: `struct gpiodev_data`.
- Attribute handlers: direction/value always; legacy edge/active_low only with `CONFIG_GPIO_SYSFS_LEGACY`.
- Legacy IRQ-backed poll support: `gpio_sysfs_request_irq()`, `gpio_sysfs_free_irq()`.

Dependencies/integration:
- Uses class/device/sysfs infrastructure, descriptor APIs, IRQ requests, and line-state notifications.
- Registers chip-level sysfs devices named `chip%d`; legacy mode also exposes base-based `gpiochipN` and global class export files.

Risks:
- Legacy sysfs edge support manually locks lines as IRQ and has FIXME comments about redundant irq resource handling.
- Export state spans flags, sysfs objects, optional IRQs, and linked lists under `sysfs_lock`; teardown ordering matters.
- Behavior differs significantly depending on `CONFIG_GPIO_SYSFS_LEGACY`, so user-visible ABI is Kconfig-sensitive.

Study notes:
- The file now supports two sysfs models at once: chip-centric export files and optional old global/class layout.
- `gpio_is_visible()` dynamically hides `direction`/`edge` based on chip capabilities and current line mode.
