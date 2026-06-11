# Research: sources/bpf-next/tools/perf/util/comm.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/comm.h`
- Purpose: public `struct comm` definition and lifecycle APIs.
- Important symbols/config: `struct comm` includes interned `comm_str`, start timestamp, list hook, `exec` flag, and tool-specific `priv/db_id` union.
- Dependencies: Linux list/types and `bool`.
- Integration role: standard perf representation for a command name over time.
- Risks: consumers should not assume `comm__str()` storage is independently owned; `priv/db_id` is explicitly tool-specific and not generic state.
- Study notes: header hides the intern table implementation behind `struct comm_str`.
