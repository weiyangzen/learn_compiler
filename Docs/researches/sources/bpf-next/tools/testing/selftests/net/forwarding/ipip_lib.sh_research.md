# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_lib.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_lib.sh`
Purpose: shared IPv4 IP-in-IP/GRE topology library for flat and hierarchical scenarios, with parameterized tunnel type and optional key arguments; important symbols are `sw*_flat_create/destroy`, `sw*_hierarchical_create/destroy`, and `test_mtu_change(encap)`; it depends on `lib.sh` helpers for VRFs, interfaces, VLANs, and tunnel lifecycle, and all `ipip_*` wrappers are thin front-ends over it; study note: teardown paths look symmetric, and unlike `ip6gre_lib.sh` there is no remote-address mutation helper here.
