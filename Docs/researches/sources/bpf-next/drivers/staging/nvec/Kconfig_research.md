# Research: sources/bpf-next/drivers/staging/nvec/Kconfig

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/Kconfig`
- Purpose: Kconfig surface for the NVIDIA embedded controller stack and its child function drivers.
- Key config: `MFD_NVEC` selects `MFD_CORE`; child drivers are `KEYBOARD_NVEC`, `SERIO_NVEC_PS2`, `NVEC_POWER`, `NVEC_PAZ00` with standard subsystem dependencies (`INPUT`, `SERIO`, `POWER_SUPPLY`, `LEDS_CLASS`).
- Integration: models NVEC as an MFD parent with keyboard, PS/2 mouse, power, and OEM LED children.
- Study notes: all child modules depend on `MFD_NVEC`; the parent is Tegra-specific (`ARCH_TEGRA`).
