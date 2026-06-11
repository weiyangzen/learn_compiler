# Research: sources/bpf-next/include/linux/bpf_mprog.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf_mprog.h`
- Purpose: generic in-kernel multi-program attachment framework for ordered sets of BPF programs/links, with double-buffered entry swapping and revision tracking.
- Important symbols:
  - Core structures: `bpf_mprog_fp` (program slot), `bpf_mprog_cp` (link slot), `bpf_mprog_entry` (active view), `bpf_mprog_bundle` (two entries + shared metadata), `bpf_tuple`.
  - Iteration macros: `bpf_mprog_foreach_tuple()` and `bpf_mprog_foreach_prog()`.
  - Lifecycle helpers: `bpf_mprog_bundle_init()`, `bpf_mprog_peer()`, count/revision helpers, entry copy/clear/grow/shrink/read/write, release tracking, and commit.
  - Control-plane APIs: `bpf_mprog_attach()`, `bpf_mprog_detach()`, `bpf_mprog_query()`.
  - Capability helpers: `bpf_mprog_supported()` and `bpf_mprog_detach_empty()` currently special-case `BPF_PROG_TYPE_SCHED_CLS`.
- Configuration/state:
  - Maximum slots: `BPF_MPROG_MAX = 64`, with one slot reserved for NULL termination in practice via `bpf_mprog_max()`.
  - Revision is an `atomic64_t` incremented on commit.
- Dependencies: core `linux/bpf.h`, RCU conventions, external locking by the embedding subsystem.
- Integration role: lets subsystems like TCX manage ordered program/link chains without reimplementing dependency-resolution and swap mechanics.
- Risks:
  - Correctness depends on the caller performing external locking and RCU grace periods around entry swaps.
  - `WRITE_ONCE`/`READ_ONCE` only protect individual slot visibility; broader structural consistency is caller-managed.
  - Non-link detach defers `bpf_prog_put()` until post-swap commit via `ref`.
- Study notes: the long header comment is the key design document; read it before the helpers.
