# Research: sources/bpf-next/include/net/sctp/constants.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/constants.h`
- Purpose: central SCTP protocol constants, enums, limits, timers, retransmission reasons, auth constants, and state-machine subtype helpers.
- Important symbols: event/state enums (`sctp_event_type`, `sctp_event_timeout`, `sctp_state`, `sctp_sock_state`), subtype constructors (`SCTP_ST_*`), TSN map sizing constants, timer defaults, PMTU constants, auth HMAC IDs, retransmit/cwnd enums.
- Dependencies/integration: shared across essentially all SCTP headers and implementation files; also maps kernel state to UAPI expectations in some places.
- Risks: many protocol assumptions are encoded numerically here. Changing values affects wire behavior, timer semantics, TSN gap capacity, and userspace compatibility.
- Study notes: this is the SCTP “vocabulary” header. The comments are unusually informative and worth keeping with the numeric definitions.
