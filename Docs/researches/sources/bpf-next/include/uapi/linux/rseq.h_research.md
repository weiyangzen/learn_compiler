# Research: sources/bpf-next/include/uapi/linux/rseq.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rseq.h`
- Purpose: UAPI for restartable sequences registration and per-thread shared control area.
- Important symbols/config: `struct rseq_cs`, `struct rseq`, CPU-id sentinel enums, `RSEQ_FLAG_*`, `RSEQ_CS_FLAG_*`, and `struct rseq_slice_ctrl` for time-slice extension state.
- Dependencies/integration: used with the `rseq` syscall and auxvec-provided feature/alignment sizes; includes byteorder only for broader arch consistency.
- ABI details: `struct rseq` is size-versioned by allocation size, 32-byte aligned, and extensible via trailing `end[]`; comments precisely define single-copy atomicity expectations.
- Risks: this header is extremely ABI-sensitive: field alignment, per-thread ownership, and feature-size rules matter. Historical flag bits remain defined but unsupported.
- Study notes: the key concept is shared kernel/userspace state used to validate short critical sections against CPU migration/preemption.
