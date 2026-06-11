# Research: sources/bpf-next/include/linux/pr.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pr.h`
Defines block-layer persistent reservation support contracts. Key data structures are `pr_keys`, `pr_held_reservation`, and `pr_ops`, covering register/reserve/release/preempt/clear and readback operations. Integration role is between generic block code and device-specific reservation implementations; study notes are that `pr_read_keys()` uses a retry-by-size protocol and that the API is storage-semantic, not just bookkeeping.
