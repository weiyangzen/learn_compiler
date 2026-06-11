# Research: sources/bpf-next/net/sctp/debug.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/debug.c`
Purpose: provides string tables and lookup helpers for SCTP debug names: chunk IDs, states, event types, primitives, “other” events, and timers.

Important symbols/configuration:
- `sctp_cname()`, `sctp_pname()`, `sctp_oname()`, `sctp_tname()` convert subtype unions to readable names.
- `sctp_state_tbl`, `sctp_evttype_tbl`, `sctp_status_tbl` expose state-machine-readable labels.
- `BUILD_BUG_ON` in `sctp_tname()` checks timer enum/table consistency.

Dependencies:
- Only SCTP public enums/types.

Integration role:
- Used by debug/logging paths elsewhere in the SCTP subsystem.

Risks:
- Table drift against enum values would break diagnostics; only timer table has an explicit build-time size check here.

Study notes:
- Small file, but useful when reading state-machine traces.
