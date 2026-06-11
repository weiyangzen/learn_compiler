# Research: sources/bpf-next/arch/xtensa/include/asm/mmu_context.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/mmu_context.h`
Purpose: ASID allocation, context activation, and `switch_mm` policy for MMU builds.
Key pieces: per-CPU `asid_cache`; `get_new_mmu_context()`, `activate_context()`, `switch_mm()`, and `init_new_context()`; ASID encoding uses reserved low values and `ASID_INSERT()`.
Integration/risk/study: icache flush on migration and ASID version rollover are the important semantics; this is core address-space switching logic.
