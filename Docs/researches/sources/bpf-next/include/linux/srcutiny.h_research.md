# Research: sources/bpf-next/include/linux/srcutiny.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/srcutiny.h`
- Purpose / key symbols / deps: tiny SRCU backend for small systems. Defines compact `struct srcu_struct` with dual nesting counters, grace-period state, callback queue, work/irq_work, and inline implementations for lock/unlock and fast conversions using integer-index/pointer tricks.
- Integration / risks / study notes: tiny SRCU uses global-ish small-state bookkeeping instead of per-CPU trees, and many advanced operations collapse to `synchronize_srcu()`. Risks are hidden in the simplified indexing (`idx` encoded into fake percpu pointers), preemption-based critical sequencing, and no-op flavor checks, so misuse won’t be caught here unless higher-level debug config does it.
