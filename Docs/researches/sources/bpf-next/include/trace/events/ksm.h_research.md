# Research: sources/bpf-next/include/trace/events/ksm.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/ksm.h`
- Purpose: traces KSM scan boundaries, process enter/exit, page merge/remove operations, and advisor decisions.
- Important symbols: scan template (`ksm_start_scan` / `ksm_stop_scan`), enter/exit template, merge/remove events, and `ksm_advisor`.
- Dependencies/integration: payloads are intentionally simple, mostly raw pointers/PFNs and error codes from KSM internals.
- Risk/study note: pointer-heavy schema is useful for correlating kernel objects during debugging, but not portable or meaningful without matching runtime context.
