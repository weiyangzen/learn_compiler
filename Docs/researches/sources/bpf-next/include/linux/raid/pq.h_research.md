# Research: sources/bpf-next/include/linux/raid/pq.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/raid/pq.h`
RAID6 parity/recovery algorithm registry plus kernel/user-space test harness compatibility shims. Important symbols are `struct raid6_calls`, `struct raid6_recov_calls`, the exported algorithm tables, Galois-field tables, recovery function pointers, and `raid6_select_algo()`; risks are architecture/feature-dependent algorithm selection, non-const global dispatch, and divergence between kernel and user-space test scaffolding.
