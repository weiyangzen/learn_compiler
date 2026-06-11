# Research: sources/bpf-next/include/linux/rseq_types.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rseq_types.h`
Purpose: type definitions backing per-task rseq state and optional MM-CID state. Important symbols: `struct rseq_event`, `struct rseq_ids`, `union rseq_slice_state`, `struct rseq_slice`, `struct rseq_data`, and under `CONFIG_SCHED_MM_CID`, `struct sched_mm_cid`, `struct mm_cid_pcpu`, `struct mm_mm_cid`.
Dependencies/integration: consumed by scheduler, rseq core, and MM CID management; layout comments show some fields are ordered for atomic/packed access. Risks/study notes: bitfield-like packing is done manually via unions and adjacent bytes, so layout assumptions are important.
