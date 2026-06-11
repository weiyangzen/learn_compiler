# Research: sources/bcc/tools/old/tcptop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/tcptop.py`
Purpose: periodically summarizes per-connection TCP send/receive throughput, with PID/container/family filters. Important symbols: IPv4/IPv6 key structs, maps `*_send_bytes`, `*_recv_bytes`, `sock_store`, helpers `tcp_send_entry/ret` and `kprobe__tcp_cleanup_rbuf`, plus batch-delete support detection. Dependencies/integration: uses `filter_by_containers(args)` and runtime kernel capability checks for `items_lookup_and_delete_batch()` and `tcp_sendpage`. Risks/study notes: one code path unconditionally clears `FILTER_FAMILY` after optional substitution, which effectively disables the IPv4/IPv6 filter and looks like a bug; transport-level tracing can be expensive under high event rates, and address display depends on socket fields at probe time.
