# Research: sources/bpf-next/include/linux/textsearch_fsm.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/textsearch_fsm.h`
- Purpose: token definitions for a finite-state-machine flavored text-search/pattern engine.
- Important symbols: token type enums `TS_FSM_*`, recurrence enums `TS_FSM_SINGLE/PERHAPS/ANY/MULTI/HEAD_IGNORE`, `struct ts_fsm_token`.
- Dependencies: only integer types.
- Integration role: provides compact token encoding likely consumed by an FSM-based textsearch implementation.
- Risks/study notes: this file is purely declarative; the recurrence/type enums are effectively ABI within the in-kernel matcher implementation, so parser and executor must stay aligned.
