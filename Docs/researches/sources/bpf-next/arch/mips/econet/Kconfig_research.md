# Research: sources/bpf-next/arch/mips/econet/Kconfig

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/econet/Kconfig`
Purpose: Kconfig for EcoNet SoC family and bundled DT selection. Key configuration: `SOC_ECONET_EN751221` selects clocks, IRQ_MIPS_CPU, PCI, SMP-related options; optional builtin DT `DTB_ECONET_SMARTFIBER_XP8421_B`. Integration: gates the minimalist `arch/mips/econet` platform code. Study note: help text says the family is single-core, but config still selects `SMP`/`SMP_UP`, signaling reuse of common SMP-capable infrastructure.
