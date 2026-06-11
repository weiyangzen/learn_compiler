# Research: sources/bpf-next/arch/mips/generic/init.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/init.c`
Purpose: core generic-MIPS boot path for FDT discovery, legacy machine detection, DT fixups, SMP registration, time init, and IRQ init. Key symbols: static `fdt`, `mach`, `mach_match_data`, `plat_get_fdt()`, `prom_init()`, `plat_mem_setup()`, `device_tree_init()`, `apply_mips_fdt_fixups()`, `plat_time_init()`, `arch_init_irq()`. Dependencies/integration: consumes UHI/appended/builtin DTs or legacy `MIPS_MACHINE` descriptors, applies board `fixup_fdt` callbacks, initializes cmdline via firmware helpers, picks CPS/vSMP/UP SMP ops, and calibrates timers from board callbacks or CPU clocks. Risks/study: `BUG_ON()` is used for missing FDT or unrecognized legacy machine; VEIC interrupt handling is only partially implemented elsewhere.
