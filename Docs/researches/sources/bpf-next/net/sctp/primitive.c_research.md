# Research: sources/bpf-next/net/sctp/primitive.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/primitive.c`
Purpose: thin wrappers that turn user-level SCTP primitives into state-machine events.

- The `DECLARE_PRIMITIVE(name)` macro generates `sctp_primitive_<NAME>()` functions that package `event_type`, primitive subtype, current association state, and endpoint pointer, then call `sctp_do_sm(..., GFP_KERNEL)`.
- Visible primitives are `ASSOCIATE`, `SHUTDOWN`, `ABORT`, `SEND`, `REQUESTHEARTBEAT`, `ASCONF`, and `RECONF`.
- Dependencies: the generic SCTP state machine (`sctp_do_sm`) and subtype/event encoding macros.
- Integration role: socket-layer operations eventually funnel user intent into these wrappers rather than mutating association state directly.
- Risks: logic is intentionally absent here; behavior depends entirely on the downstream state machine, so these wrappers are only as safe as their caller-supplied `asoc`/`arg`.
- Study notes: useful as an index of high-level protocol operations exposed to the rest of the stack.
