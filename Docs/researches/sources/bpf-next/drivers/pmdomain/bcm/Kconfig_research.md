# Research: sources/bpf-next/drivers/pmdomain/bcm/Kconfig

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/bcm/Kconfig`
Purpose: Kconfig menu for Broadcom PM-domain drivers. Important symbols/configuration: `BCM2835_POWER`, `RASPBERRYPI_POWER`, `BCM_PMB`, and `BCM63XX_POWER`, with architecture-specific defaults and generic-PM/reset selections. Dependencies: various Broadcom architecture families, OF, and firmware requirements for Raspberry Pi. Integration role: exposes four distinct implementations covering register-level, firmware-mediated, PMB-bus, and simple bitmask-based domain controllers. Risks: `RASPBERRYPI_POWER` depends on `RASPBERRYPI_FIRMWARE=y`, intentionally disallowing it as a module against a modular firmware driver. Study notes: Broadcom has multiple unrelated power-domain mechanisms, so this menu is especially heterogeneous.
