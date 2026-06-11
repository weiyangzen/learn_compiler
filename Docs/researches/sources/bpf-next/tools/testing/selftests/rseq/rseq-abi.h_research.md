# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-abi.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-abi.h`
- Purpose: canonical userspace ABI definition for the `rseq` syscall and TLS structure layout.
- Important symbols: `enum rseq_abi_cpu_id_state`, `enum rseq_abi_flags`, `enum rseq_abi_cs_flags`, `struct rseq_abi_cs`, `struct rseq_abi_slice_ctrl`, and `struct rseq_abi`.
- Dependencies/integration: included by `rseq.h`; all architecture headers and `rseq.c` depend on exact field order/alignment. `cpu_id`, `rseq_cs`, `node_id`, `mm_cid`, and `slice_ctrl` are the fields directly consumed by inline asm and slice tests.
- Risks: layout is ABI-sensitive. Any field reordering/alignment change would break hard-coded offsets in arch backends such as x86. Flexible feature growth is intentional; callers must gate access using `rseq_size`.
- Study notes: the comments are valuable: they define thread ownership, atomicity expectations, restart semantics, and why `rseq_cs` must be cleared before unloading generated code or reclaiming descriptor memory.
