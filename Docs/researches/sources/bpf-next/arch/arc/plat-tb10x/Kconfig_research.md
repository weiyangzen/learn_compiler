# Research: sources/bpf-next/arch/arc/plat-tb10x/Kconfig

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-tb10x/Kconfig`
Purpose: Kconfig entry for Abilis TB10x ARC700-based platforms. Important symbols are `ARC_PLAT_TB10X` and selected subsystems `PINCTRL`, `PINCTRL_TB10X`, `PINMUX`, `GPIOLIB`, `GPIO_TB10X`, and `TB10X_IRQC`. Integration role: turns on the TB10x platform definition and supporting drivers. Study note: unlike the Synopsys boards, this platform support is intentionally thin and leans on separate pinctrl/GPIO/IRQ drivers.
