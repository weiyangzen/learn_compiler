# Research: sources/bpf-next/arch/arm/mm/pmsa-v8.c

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/pmsa-v8.c`
- Purpose: ARMv8 PMSA MPU layout builder using inclusive base/limit regions instead of v7 subregions.
- Key symbols/config: range arrays `io[]` and `mem[]`, `pmsav8_adjust_lowmem_bounds()`, `pmsav8_setup_*()` helpers, `is_region_fixed()`, `pmsav8_setup()`. Fixed slots include `PMSAv8_KERNEL_REGION` and optional `PMSAv8_XIP_REGION`.
- Dependencies/integration: Uses `memblock.memory.regions[0]`, generic range helpers `add_range()` / `subtract_range()`, `vectors_base`, kernel image boundaries, and shared `mpu_rgn_info`.
- Risks/study notes: Assumes a single contiguous RAM bank from `PHYS_OFFSET`; later banks are dropped. Region programming validates fixed regions by rereading early-programmed registers rather than reprogramming them, so boot-time setup must match these expectations exactly.
