# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre_key.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre_key.sh`
Purpose: same flat GRE test but with a single shared GRE key; key config is `key 233` on both tunnel endpoints and the reused ping/MTU tests; it depends on `ipip_lib.sh` and `lib.sh`; study note: extra `gre` arg to `test_mtu_change` is meaningful here because the library logs the encapsulation name.
