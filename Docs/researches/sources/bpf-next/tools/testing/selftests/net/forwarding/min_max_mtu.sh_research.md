# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/min_max_mtu.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/min_max_mtu.sh`
Purpose: validates device-advertised `min_mtu`/`max_mtu` limits and verifies real traffic at those boundaries on a simple VLAN topology; key symbols are `min_max_mtu_get_if()`, `ensure_compatible_min_max_mtu()`, `mtu_set_all_if()`, and per-protocol ping size derivations; it depends on `lib.sh` for VRFs, VLANs, `mtu_set/restore`, and ping helpers; study notes: it skips IPv6 minimum-MTU traffic because IPv6 has a stricter floor, and it assumes all involved lower/upper devices expose compatible min/max values before traffic checks.
