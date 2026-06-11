# Research: sources/bpf-next/tools/testing/selftests/net/sctp_hello.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/sctp_hello.c`
- Purpose: simple SCTP client/server utility used by shell tests to establish or reject SCTP connections under specific network/VRF setups.
- Important symbols/configuration: `set_addr()` fills IPv4/IPv6 sockaddr storage; `do_client()` optionally binds a source address before `connect()` and then blocks on zero-length `recv`; server `main()` optionally uses `SO_BINDTODEVICE`, then `bind()`/`listen()`/`accept()`.
- Dependencies/integration: uses `IPPROTO_SCTP` sockets and is invoked by `sctp_vrf.sh` inside namespaces.
- Risks/study notes: error handling is minimal and stringly typed; `set_addr()` relies on pre-set `ss_family`; zero-length `recv()` is only a synchronization point, not application protocol logic.
