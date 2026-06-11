# Research: sources/bpf-next/kernel/locking/lockdep_states.h

Source group: `group-003920-692d805656d2`
Grouped report: `Docs/researches/groups/group-003920-692d805656d2_research.md`

## `sources/bpf-next/kernel/locking/lockdep_states.h`
- Purpose: declares the lockdep state list that drives macro expansion elsewhere.
- Important symbols: only two states are defined here, `HARDIRQ` and `SOFTIRQ`, through `LOCKDEP_STATE(...)`.
- Integration role: `lockdep_internals.h` and `lockdep.c` repeatedly include this header to generate usage enums, masks, string tables, and per-state formatting logic. The comment notes that `include/linux/lockdep.h`’s `XXX_LOCK_USAGE_STATES` must be kept in sync.
- Risks/study notes: this file is tiny but high-leverage. Adding or removing a state changes enum layout, bitmask constants, usage-string tables, proc output, and diagnostics across the subsystem.
