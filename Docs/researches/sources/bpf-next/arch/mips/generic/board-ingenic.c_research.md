# Research: sources/bpf-next/arch/mips/generic/board-ingenic.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/board-ingenic.c`
Purpose: generic-machine descriptor and FDT fixups for Ingenic SoCs, plus simple halt/suspend behavior. Key symbols: `ingenic_get_system_type()`, `ingenic_force_12M_ext()`, `ingenic_fixup_fdt()`, `ingenic_of_match[]`, `MIPS_MACHINE(ingenic)`, `ingenic_pm_init()`. Dependencies/integration: matches on DT compatibles, sets `mips_machtype/system_type`, optionally injects a 32MB `/memory` for `qi,lb60`, tweaks CGU oscillator divider on older SoCs, and installs XBurst halt/suspend ops. Risks/study: direct early `ioremap()`/CGU writes are tied to legacy clock assumptions; fixups mutate hardware based on DT clock-frequency thresholds.
