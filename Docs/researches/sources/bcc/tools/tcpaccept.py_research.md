# Research: sources/bcc/tools/tcpaccept.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpaccept.py`
- Purpose: traces successful TCP accepts by instrumenting `inet_csk_accept()` and emits local/remote addresses and ports.
- Important symbols: separate `ipv4_data_t` / `ipv6_data_t`; protocol extraction workaround `##GET_SK_PROTOCOL##`; container filters prepended by `filter_by_containers(args)`.
- Dependencies/config: BCC kretprobe on `inet_csk_accept`, optional PID/port/IP-family/cgroup/mntns filters, `printb` formatting.
- Integration role: connection-accept event tracer for server-side TCP activity.
- Risks/study notes: depends on fragile socket-struct field layout; protocol-reading fallback uses offset heuristics around `sk_protocol`/`sk_gso_max_segs`; only emit path is return probe, so failed accepts are naturally excluded.
