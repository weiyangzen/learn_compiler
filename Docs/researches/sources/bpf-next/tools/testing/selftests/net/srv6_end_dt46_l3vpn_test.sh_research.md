# Research: sources/bpf-next/tools/testing/selftests/net/srv6_end_dt46_l3vpn_test.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dt46_l3vpn_test.sh`
- Purpose: full topology selftest for SRv6 `End.DT46` L3VPN, validating both IPv4 and IPv6 tenant-isolated VRF forwarding over an IPv6 SRv6 core.
- Important symbols/configuration: `LOCALSID_TABLE_ID=90`, tenant VRF tables `100/200`, locator/service prefixes, and helper functions `setup_rt_networking`, `setup_hs`, `setup_vpn_config`; `setup_vpn_config()` installs seg6 encap routes in VRFs plus `seg6local action End.DT46 vrftable <tid>` on egress and a localsid rule for `fc00::/16`.
- Dependencies/integration: sources `lib.sh`; requires root, `ip`, `ping`, `vrf` support, proxy ARP/NDP sysctls, network namespaces, and kernel SRv6/VRF support.
- Risks/study notes: topology is elaborate and stateful, with repeated per-node sysctl mutations; validation is black-box connectivity/isolation only, so route-programming bugs may surface as generic ping failures; cleanup depends on `cleanup_all_ns`.
