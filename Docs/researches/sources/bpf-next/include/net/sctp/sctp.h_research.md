# Research: sources/bpf-next/include/net/sctp/sctp.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/sctp.h`
- Purpose: top-level SCTP subsystem header exposing cross-file APIs, globals, stats hooks, utility inlines, IPv6 stubs, and general subsystem entry points.
- Important symbols: protocol/socket/input/output function prototypes, SNMP macros (`SCTP_INC_STATS`), SCTP MIB enum, debug object-count macros, helpers like `sctp_assoc2id()`, `sctp_assoc_to_state()`, address-family converters, PMTU helpers, and PLPMTUD control helpers on transports.
- Dependencies/integration: includes `structs.h` and `constants.h`, plus broad kernel socket/network infrastructure; acts as a façade over protocol.c, socket.c, input.c, stream.c, and IPv6-specific pieces.
- Risks: many helpers assume fully initialized association/transport/socket internals; some embed compatibility adjustments (`sctp_assoc_to_state()` adds UAPI offset). PMTU/PLPMTUD helpers mutate transport state inline.
- Study notes: use this as the subsystem map. It tells you which source files own which behaviors and which operations are globally visible.
