# Research: sources/bpf-next/arch/powerpc/platforms/powernv/subcore-asm.S

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/subcore-asm.S`
Purpose: low-level secondary-thread half of POWER8 split-core transition, moving secondaries to real mode, waiting for HID0 split bits, restoring critical SPRs, and returning to virtual mode. Important symbols are `split_core_secondary_loop`, `SYNC_STEP_REAL_MODE`, and the saved/restored SPR set (`LDBAR`, `PMMAR`, `PMCR`, `RPR`, `SDR1`).

Dependencies/integration: paired directly with `subcore.c` state machine and `subcore.h` sync-step constants. Risks are predictable for assembly transition code: any mismatch in HID0 semantics, SPR save/restore set, or real/virtual mode handoff would be catastrophic and hard to debug.
