# Research: sources/bpf-next/drivers/power/reset/Kconfig

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/Kconfig`
Purpose: configuration surface for board/SoC reset, power-off, and reboot-mode drivers.

Important symbols/config: `menuconfig POWER_RESET` gates the whole subtree; most entries are arch- or MFD-specific. Hidden/shared pieces include `REBOOT_MODE`, `SYSCON_REBOOT_MODE`, and `NVMEM_REBOOT_MODE`, which support reboot-reason/mode infrastructure rather than direct reset only.

Dependencies/integration: options select required frameworks (`MFD_SYSCON`, `REGMAP_I2C`, `REBOOT_MODE`, etc.) and bind drivers to OF, PCI, I2C, ACPI, or platform-specific subsystems.

Risks/study notes: defaults can auto-enable handlers on some SoCs; multiple drivers may compete for the same restart/poweroff role, so priorities and legacy `pm_power_off` usage matter.
