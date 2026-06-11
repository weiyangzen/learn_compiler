# Research: sources/bpf-next/arch/arm/mm/pmsa-v7.c

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/pmsa-v7.c`
- Purpose: ARMv7 PMSA MPU region planning and programming for noMMU systems.
- Key symbols/config: region model `struct region { base, size, subreg; }`, `allocate_region()`, `try_split_region()`, `pmsav7_adjust_lowmem_bounds()`, `pmsav7_setup()`, `mpu_setup_region()`. CP15 vs V7-M register access is split by `CONFIG_CPU_V7M`; XIP handling by `CONFIG_XIP_KERNEL`.
- Dependencies/integration: Consumes `memblock` memory layout, uses `vectors_base` from `nommu.c`, updates global `mpu_rgn_info`, and is dispatched from `nommu.c` based on `MMFR0_PMSA`.
- Risks/study notes: Region fitting is constrained by power-of-two sizing and subregion granularity, so RAM may be truncated and later `memblock_remove()`d. Probe/setup reserve one MPU slot for capability discovery and one or more fixed-purpose slots, which makes region pressure important on small MPUs.
