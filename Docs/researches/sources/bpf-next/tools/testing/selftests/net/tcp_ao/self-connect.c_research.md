# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/self-connect.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/self-connect.c`
- Purpose: exercises TCP-AO on loopback self-connect sockets, including symmetric key IDs and repair/restore on a self-connected socket.
- Important symbols/config: `local_addr` is configured on `lo`; `setup_lo_intf()` picks `::1/128` for IPv6 or `127.0.0.1/8` for IPv4; `tcp_self_connect()` can test same key IDs, different key IDs, and repair-based restore.
- Flow: creates one socket, installs AO keys (single or paired opposite `sndid`/`rcvid`), binds and connects to itself via `__test_connect_socket(..., "lo", ...)`, runs echo verification, then optionally checkpoints/restores onto a new port and re-verifies.
- Dependencies/integration: depends on `test_add_key()`, `test_add_repaired_key()`, repair helpers, `trace_ao_event_expect()` for `TCP_AO_RNEXT_REQUEST`, and counter readers.
- Verification: checks both `TCPAOGood` netstat growth and per-socket AO counters; restore mode intentionally shifts port numbers before restore.
- Risks/study notes: restore with different key IDs intentionally re-adds keys in reversed order and expects `rnext` changes from first-segment negotiation, so event order matters more than raw socket survival.
