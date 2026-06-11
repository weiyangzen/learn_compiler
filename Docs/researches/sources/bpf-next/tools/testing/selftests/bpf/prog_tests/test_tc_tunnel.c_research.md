# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tc_tunnel.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tc_tunnel.c`
- Purpose: comprehensive end-to-end TC encapsulation/decapsulation test matrix across many tunnel families, with kernel decap and BPF decap comparisons.
- Key symbols: `struct subtest_cfg` describes tunnel type, address family, extra decap args, FOU/MPLS requirements, GSO expectations, and program FDs; `subtests_cfg[]` enumerates all tunnel variants.
- Execution path: global `setup()` creates client/server namespaces and veth pair; `subtest_setup()` assigns addresses and finds per-tunnel encapsulation programs named `__encap_<tun>_<macmode>`; `run_test()` validates plain connectivity, then connectivity with client BPF encapsulation plus optional kernel decap, then BPF decap on server TC ingress.
- Dependencies/integration: depends on `test_tc_tunnel.skel.h`, many `ip`/`tc`/`sysctl` commands, FOU port management, MPLS kernel config, and `network_helpers` socket helpers.
- Risks/study notes: this file is highly environment-sensitive and encodes many protocol-specific branches; it is useful as a map of how the test harness composes tunnel coverage from a single configuration table.
