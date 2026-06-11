# Research: sources/bpf-next/tools/perf/util/lock-contention.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/lock-contention.h`
- Purpose: shared types/constants/APIs for lock contention tooling.
- Important symbols/config:
  - Core state types: `lock_filter`, `lock_delay`, `lock_stat`, `lock_seq_stat`, `thread_stat`, `lock_contention`.
  - Constants: sequence states, `MAX_LOCK_DEPTH`, `LOCKHASH_BITS/SIZE`, `CONTENTION_STACK_DEPTH/SKIP`, `LCB_F_*` trace flags.
  - Optional BPF skeleton entry points are gated by `HAVE_BPF_SKEL`; stub inline no-op versions exist otherwise.
- Dependencies: Linux list/rbtree types plus forward declarations for perf structures.
- Integration role: central schema tying event readers, BPF collection, filtering, and report generation together.
- Risks:
  - Several fields are raw pointers/arrays with ownership outside the header; lifecycle discipline matters.
  - Stubbed no-op functions under `!HAVE_BPF_SKEL` can hide missing feature support unless callers validate behavior.
- Study notes: `lock_stat` is the main aggregation payload; `lock_contention` is the runtime/session object.
