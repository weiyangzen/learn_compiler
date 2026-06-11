# Research: sources/bcc/tools/old/tcpaccept.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/tcpaccept.py`
Purpose: traces successful TCP accepts and prints local/remote addresses. Important symbols: `kretprobe__inet_csk_accept`, manual extraction of `sk_protocol` bitfield, family-specific address reads, and `inet_ntoa()` formatting. Dependencies/integration: hooks transport-layer accept path rather than syscalls, so it observes accepted sockets regardless of userspace wrapper. Risks/study notes: IPv6 support is intentionally partial (“last four bytes” only); the bitfield workaround is layout-sensitive; no PID filter is actually injected despite placeholder substitution logic.
