# Research: sources/bpf-next/tools/testing/selftests/net/pmtu.sh

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/pmtu.sh`
- Purpose and role: large kselftest shell harness for PMTU behavior across plain routed paths, policy routing, multipath, tunnels (`vxlan`, `geneve`, `fou`, `gue`, `ipip`, `sit`, `ip6tnl`, `vti/vti6`), bridges, and OVS. The `tests` table is the manifest; `run_test()`/`run_test_nh()` execute each case, optionally rerunning with nexthop objects.
- Important symbols and dependencies: topology constants (`prefix4`, `prefix6`, segment ids, `routes`, `nexthops`, `routes_nh`), setup helpers (`setup_namespaces`, `setup_routing[_old|_new]`, tunnel/bridge/OVS/XFRM builders), inspection helpers (`route_get_dst_pmtu_from_exception`, `link_get_mtu`, `mtu_parse`), validation (`check_pmtu_value`). Relies heavily on `lib.sh`, `ip`, `ping`/`ping6`, `tc`, `tcpdump`, `ovs-vsctl`, local `openvswitch/ovs-dpctl.py`, `socat`, `nettest`, kernel modules `fou`/`fou6`, and root privileges.
- Risks and study notes: state is global and cleanup-sensitive (`tcpdump_pids`, `nettest_pids`, `tmpoutfile`, namespace vars); failures can stem from missing kernel features/tools rather than logic. Coverage is broad but shell-parsed data is fragile (`mtu_parse`, whitespace-tokenized config tables). Study `setup()` dispatch plus the core generic test families (`test_pmtu_ipvX`, `test_pmtu_ipvX_over_*`, VTI tests, list/flush/cleanup/route-change tests) before the wrappers.
