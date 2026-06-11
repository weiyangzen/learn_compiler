# Research: sources/bpf-next/include/net/sctp/command.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/command.h`
- Purpose: command-object layer for SCTP state machine side effects.
- Important symbols: `enum sctp_verb`, `union sctp_arg`, `SCTP_ARG_CONSTRUCTOR` macros generating typed constructors, `struct sctp_cmd`, `struct sctp_cmd_seq`, and helpers `sctp_init_cmd_seq()`, `sctp_add_cmd_sf()`, `sctp_next_cmd()`.
- Dependencies/integration: depends on SCTP state and core structs via `constants.h` and `structs.h`; state functions enqueue verbs, later execution code interprets them.
- Risks: fixed command buffer size (`SCTP_MAX_NUM_COMMANDS`) means overflow is a hard `BUG_ON`; union typing is manual and relies on matching verb/object conventions.
- Study notes: this is a classic separation-of-decision-from-effect design. Read it with `sm.h`: state functions return dispositions and emit command sequences instead of performing every action inline.
