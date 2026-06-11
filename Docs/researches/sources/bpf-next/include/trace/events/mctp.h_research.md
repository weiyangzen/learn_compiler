# Research: sources/bpf-next/include/trace/events/mctp.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/mctp.h`
- Purpose: traces MCTP socket-key acquisition and release lifecycle.
- Important symbols: internal enum constants `MCTP_TRACE_KEY_*`, exported with `TRACE_DEFINE_ENUM`, and events `mctp_key_acquire` / `mctp_key_release`.
- Dependencies/integration: tied to `struct mctp_sk_key` fields `peer_addr`, `local_addr`, and `tag`. Risk/study note: release reason strings are explicit and stable; other key semantics live in MCTP socket logic not shown here.
