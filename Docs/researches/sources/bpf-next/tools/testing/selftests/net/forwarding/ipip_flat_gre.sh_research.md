# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre.sh`
Purpose: flat-topology IPv4 GRE-over-IPv4 smoke test with MTU validation; important symbols are `sw1_flat_create gre ...`, `sw2_flat_create gre ...`, `gre_flat4()`, and `test_mtu_change gre`; it depends on `ipip_lib.sh` for topology and packet-size logic plus `lib.sh` for harness utilities; integration role is a minimal scenario wrapper with little in-file risk.
