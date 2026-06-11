# Research: sources/bpf-next/drivers/soc/microchip/Kconfig

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/microchip/Kconfig`
- Purpose: build-time menu for Microchip PolarFire SoC support under `drivers/soc/microchip/`.
- Important symbols: `POLARFIRE_SOC_IRQ_MUX`, `POLARFIRE_SOC_SYS_CTRL`, `POLARFIRE_SOC_SYSCONS`.
- Dependencies/integration: `IRQ_MUX` depends on `ARCH_MICROCHIP` and selects `REGMAP`; `SYS_CTRL` depends on mailbox and MTD support; `SYSCONS` selects `MFD_CORE` and is effectively foundational for clocks/resets.
- Study notes: `POLARFIRE_SOC_SYSCONS` defaults to `y`, so syscon/MFD plumbing is treated as core platform infrastructure, while system-controller support is optional and modular.
