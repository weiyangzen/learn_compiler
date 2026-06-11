# Research: sources/bpf-next/arch/sh/kernel/setup.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/setup.c`
- Purpose: main arch setup path: boot parameter decoding, initrd validation, command-line construction, machine-vector setup, early device/FDT init, paging setup, memory-resource registration, and final CPU-name formatting.
- Integration: central bootstrap nexus for `enable_mmu()`, `setup_initial_init_mm()`, `paging_init()`, `sh_mv_setup()`, `plat_early_device_setup()`, and SMP setup. Risk/study: `__add_active_range()` currently assumes at most one active range per node and also bolts PMB mappings for newly activated RAM.
