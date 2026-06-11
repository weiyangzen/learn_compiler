# Research: sources/bpf-next/tools/testing/selftests/net/srv6_end_next_csid_l3vpn_test.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_next_csid_l3vpn_test.sh`
- Purpose: comprehensive SRv6 NEXT-C-SID flavor selftest combining control-plane validation of C-SID container layouts with data-plane IPv4/IPv6 L3VPN traffic over VRFs.
- Important symbols/configuration: defines locator block/node-function encoding via `LCBLOCK_ADDR`, `LCNODEFUNC_FMT`, `build_ipv6_addr()`, `build_csid()`, `build_lcnode_func_prefix()`; `setup_rt_local_sids()` installs `End flavors next-csid` routes and ordinary `End.DT46` decap SIDs; `CSID_CONTAINER_CFGS` drives acceptance/rejection tests for `lblen`/`nflen`; `__setup_l3vpn()` builds one-SID and two-SID policies using `encap.red`.
- Dependencies/integration: sources `lib.sh`; needs root, `ip`, `ping`, `sysctl`, `grep`, `cut`, dummy device support, `vrf`, and iproute2/kernel support for `next-csid`.
- Risks/study notes: this is the densest ABI/configuration file in the set because it tests both address-encoding logic and runtime forwarding; many helper functions construct addresses by string concatenation, so off-by-nibble mistakes are the main maintenance hazard; good file to study for practical SRv6 compressed-SID route programming patterns.
