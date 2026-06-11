# Research: sources/bpf-next/arch/powerpc/platforms/powernv/subcore.h

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/subcore.h`
Purpose: shared split-core synchronization contract between C and assembly. The main content is the ordered `SYNC_STEP_*` constants plus the `split_core_secondary_loop()` declaration and `update_subcore_sibling_mask()` export.

Dependencies/integration: consumed by `subcore.c` and `subcore-asm.S`, so constant ordering is ABI-like within this subsystem. Study note: this header is small but semantically important because the state machine relies on `<=` comparisons.
