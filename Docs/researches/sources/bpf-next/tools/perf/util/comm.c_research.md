# Research: sources/bpf-next/tools/perf/util/comm.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/comm.c`
- Purpose: interned command-name string storage for `struct comm`, reducing duplication and providing reference-counted lifetime management.
- Important symbols/config: hidden `struct comm_str` with RC checking; global store `_comm_strs`; lookup/insert `comm_strs__findnew`; public `comm__new`, `comm__override`, `comm__free`, `comm__str`.
- Dependencies: pthread one-time init, rw semaphores, `bsearch`, `reallocarray`, Linux refcounts, and `internal/rc_check.h`.
- Integration role: backs task/comm tracking with shared immutable command strings while preserving per-comm metadata like `start` and `exec`.
- Risks: concurrency is subtle around array removal when refcount drops to one; the sorted array must remain strictly ordered for `bsearch`; RC-check wrappers add correctness checks but also complexity.
- Study notes: `comm_strs__remove_if_last` drops the array’s owning reference when only the intern table still points at a string, allowing cleanup of unused command names.
