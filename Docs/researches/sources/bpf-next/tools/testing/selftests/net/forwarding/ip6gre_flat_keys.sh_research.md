# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_flat_keys.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_flat_keys.sh`
Purpose: same flat IPv6 GRE test shape, but exercises asymmetric `ikey`/`okey`; key config is `sw1_flat_create ... ikey 111 okey 222` and reverse values on SW2, plus remote-change retest coverage; dependencies and integration are identical to the keyed single-key variant; study note: `gre_mtu_change()` passes an unused `gre` arg to `test_mtu_change`, harmless but a copy-paste smell.
