# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k-thread-pointer.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k-thread-pointer.h`
- Purpose: OpenRISC-specific thread pointer accessor using register `r10`.
- Important symbols: `rseq_thread_pointer()`.
- Dependencies/integration: selected by `rseq-thread-pointer.h` when `__or1k__` is defined.
- Risks: hard-codes ABI knowledge for TLS register usage.
- Study notes: architecture-specific TP accessors are small but essential for `rseq_offset` math in `rseq.c`.
