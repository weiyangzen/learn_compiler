# Research: sources/bpf-next/include/trace/events/sctp.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/sctp.h`
- Purpose: exposes SCTP association/path congestion and path-MTU state for probing transport behavior.
- Important symbols/configuration: `sctp_probe_path` logs per-transport address/state/cwnd/ssthresh/flight/pathmtu; `sctp_probe` logs association-level mark, ports, path MTU, rwnd, and unacked data.
- Dependencies/integration/risk/study notes: depends on SCTP endpoint/association/transport/chunk internals and uses raw pointer-cast association IDs as stable-enough correlation tokens. The events are compact and transport-focused, so chunk content or detailed state machine transitions are not visible here.
