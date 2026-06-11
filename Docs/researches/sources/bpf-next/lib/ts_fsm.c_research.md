# Research: sources/bpf-next/lib/ts_fsm.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/ts_fsm.c`
Purpose: finite-state-machine textsearch algorithm driven by token descriptors rather than literal strings. It supports character classes and recurrence modes such as single, optional, repeated, and head-ignore.

Important symbols/config: `struct ts_fsm`, `token_map`, large `token_lookup_tbl`, `match_token()`, `fsm_find()`, and `fsm_init()`. Token semantics come from `TS_FSM_*` enums in `<linux/textsearch_fsm.h>`; `TS_IGNORECASE` is explicitly rejected.

Dependencies/integration: registers as algorithm name `fsm` with the textsearch core. Matching proceeds over caller-provided data blocks and uses `state->offset` for multi-call continuation.

Risks/study notes: matching logic is compact but subtle, especially `TS_FSM_ANY`, `TS_FSM_MULTI`, and `TS_FSM_HEAD_IGNORE`. It is “naive” in the sense that it does not precompute a dense automaton; performance and backtracking behavior are driven by token ordering and strict/non-strict mode.
