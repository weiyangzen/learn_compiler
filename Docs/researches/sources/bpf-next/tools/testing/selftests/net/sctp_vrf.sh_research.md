# Research: sources/bpf-next/tools/testing/selftests/net/sctp_vrf.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/sctp_vrf.sh`
- Purpose: network-namespace SCTP regression for VRF-aware listener selection and `net.sctp.l3mdev_accept`.
- Important symbols/configuration: `setup()` builds three namespaces, two client veths, two server VRFs, shared IPv4/IPv6 addressing, and per-table routes; `start_server()` waits for `ss -SlH` to show the bound interface; `testup()` runs 12 expected-pass/expected-fail scenarios across bound/unbound server sockets and sysctl states.
- Dependencies/integration: sources `lib.sh`, loads `sctp` and `sctp_diag`, invokes `./sctp_hello`, `ip`, `ss`, `timeout`, and per-netns `sysctl`.
- Risks/study notes: clients intentionally share identical addresses across different namespaces, so correctness depends on namespace isolation; synchronization is polling-based and can fail on slow systems; cleanup depends on `pkill sctp_hello` and socket table quiescence.
