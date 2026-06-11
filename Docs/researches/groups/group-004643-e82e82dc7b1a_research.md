## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_flat_key.sh`
Purpose: wrapper selftest for keyed IPv6 GRE in the shared “flat” topology; key symbols/config are `ALL_TESTS`, `NUM_NETIFS=6`, `setup_prepare()`, and `sw{1,2}_flat_create ... key 233`; it depends on `lib.sh` for harness/VRF/forwarding and `ip6gre_lib.sh` for topology, traffic, MTU, and remote-change helpers; integration role is a thin scenario selector, with risk mostly in cleanup/setup symmetry inherited from the library.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_flat_keys.sh`
Purpose: same flat IPv6 GRE test shape, but exercises asymmetric `ikey`/`okey`; key config is `sw1_flat_create ... ikey 111 okey 222` and reverse values on SW2, plus remote-change retest coverage; dependencies and integration are identical to the keyed single-key variant; study note: `gre_mtu_change()` passes an unused `gre` arg to `test_mtu_change`, harmless but a copy-paste smell.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier.sh`
Purpose: validates unkeyed IPv6 GRE over the “hierarchical” topology where overlay and underlay VRFs differ; important symbols are `sw{1,2}_hierarchical_create`, `gre_hier*` tests, and the remote-change cycle; it depends on `ip6gre_lib.sh` for all real mechanics and uses `lib.sh` for harness state; risk is mostly library-level because this file is only orchestration.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier_key.sh`
Purpose: hierarchical IPv6 GRE test with a shared tunnel key; key config is `key 22` passed into both switch create helpers and reused traffic/MTU/remote-change probes; dependencies are `lib.sh` and `ip6gre_lib.sh`, with this file acting as a scenario specialization; study note: header comment still says “without key”, so documentation is stale relative to code.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier_keys.sh`
Purpose: hierarchical IPv6 GRE test for distinct ingress/egress keys; key symbols are mirrored `ikey 111` / `okey 222` assignments and the usual traffic/MTU/remote-change tests; it integrates by reusing `ip6gre_lib.sh` topology and verification helpers; risk is low in-file, but like the other keyed hierarchical script its top comment is outdated.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_inner_v4_multipath.sh`
Purpose: builds a 4-switch, 2-host IPv6 underlay with an IPv4-over-GRE overlay to verify ECMP and weighted multipath hashing on inner headers; important symbols/config are `fib_multipath_hash_policy=2`, VLAN-based dual paths (`111`/`222`), `tc` counters on `$ul32`, and `multipath4_test()` using mausezahn source/destination ranges; it depends heavily on `lib.sh` helpers for VRFs, interfaces, counters, sysctls, and `multipath_eval`; study notes: `sw3_destroy()` uses `2001:Db8...` case variants (syntactically fine) and the test intentionally mutates route weights then restores them.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_inner_v6_multipath.sh`
Purpose: IPv6-inner counterpart to the previous test, checking that IPv6-over-IPv6 GRE load balances across multiple underlay next hops; key symbols are `multipath6_test()`, `sysctl_set net.ipv6.fib_multipath_hash_policy 2`, VLAN split paths, and `tc` rule deltas on `$ul32`; it integrates with `lib.sh` exactly like the IPv4-inner variant; risk/study note: behavior hinges on inner-flow entropy generation from mausezahn address ranges, so failures would point at hashing/policy handling more than pure connectivity.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_lib.sh`
Purpose: shared IPv6 GRE topology library for flat and hierarchical models, providing host creation, switch/tunnel setup, traffic probes, MTU changes, and tunnel remote-address rewrites; important symbols are `sw*_flat_create/destroy`, `sw*_hierarchical_create/destroy`, `test_traffic_ip{4,6}ip6`, `test_mtu_change`, and `flat_/hier_remote_{change,restore}`; it depends on `lib.sh` and `tc_common.sh`, and is the core integration layer for all `ip6gre_*` wrappers; visible risk: `sw2_flat_destroy()` and `sw2_hierarchical_destroy()` delete `2001:db8:2::/64`, but setup added `2001:db8:1::/64`, so cleanup appears inconsistent.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre.sh`
Purpose: flat-topology IPv4 GRE-over-IPv4 smoke test with MTU validation; important symbols are `sw1_flat_create gre ...`, `sw2_flat_create gre ...`, `gre_flat4()`, and `test_mtu_change gre`; it depends on `ipip_lib.sh` for topology and packet-size logic plus `lib.sh` for harness utilities; integration role is a minimal scenario wrapper with little in-file risk.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre_key.sh`
Purpose: same flat GRE test but with a single shared GRE key; key config is `key 233` on both tunnel endpoints and the reused ping/MTU tests; it depends on `ipip_lib.sh` and `lib.sh`; study note: extra `gre` arg to `test_mtu_change` is meaningful here because the library logs the encapsulation name.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_flat_gre_keys.sh`
Purpose: flat GRE test for asymmetric `ikey`/`okey` settings over IPv4; important symbols are the mirrored key assignments and the same `ping_test`/MTU coverage as other variants; integration is via `ipip_lib.sh` parameterized tunnel creation; risk is mostly copy-paste maintenance, not novel logic.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre.sh`
Purpose: hierarchical-topology IPv4 GRE test without keys; key symbols are `sw*_hierarchical_create gre ...` and `gre_hier4()`; it depends on `ipip_lib.sh` for VRF-separated underlay/overlay construction and on `lib.sh` for harness behavior; in practice it is a thin selector for one topology mode.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre_key.sh`
Purpose: hierarchical IPv4 GRE test with a single GRE key; important config is `key 22` on both endpoints and reuse of common ping/MTU checks; it integrates through `ipip_lib.sh`; study note: its comment still says “without key”, which is documentation drift.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre_keys.sh`
Purpose: hierarchical IPv4 GRE test using distinct ingress/egress keys; key config is the `111/222` ikey/okey pairing; dependencies are unchanged from the other `ipip_*` wrappers; risk is low in-file, with the main maintenance issue again being stale “without key” commentary.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_lib.sh`
Purpose: shared IPv4 IP-in-IP/GRE topology library for flat and hierarchical scenarios, with parameterized tunnel type and optional key arguments; important symbols are `sw*_flat_create/destroy`, `sw*_hierarchical_create/destroy`, and `test_mtu_change(encap)`; it depends on `lib.sh` helpers for VRFs, interfaces, VLANs, and tunnel lifecycle, and all `ipip_*` wrappers are thin front-ends over it; study note: teardown paths look symmetric, and unlike `ip6gre_lib.sh` there is no remote-address mutation helper here.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipmr.c`
Purpose: kselftest C fixture for IPv4 multicast routing socket/netlink APIs, covering VIF/MFC add-delete, proxy mode, flush, and namespace/device teardown edge cases; important symbols are the `FIXTURE(ipmr)`, `FIXTURE_VARIANT(ipv4)`, `nl_sendmsg_mfc()`, and tests around `MRT_*` setsockopts plus `RTM_{NEW,DEL}ROUTE`; dependencies are Linux multicast routing UAPI headers and `kselftest_harness.h`, with integration through an isolated netns and a throwaway veth pair; visible risks/study notes: only an IPv4 variant is present in this prompt, `ASSERT_LT(0, self->raw_sk)` rejects fd `0` even though that would still be valid, and several assertions rely on `system("cat ... | grep")` shelling out to `/proc`.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/lib.sh`
Purpose: the central shell helper library for forwarding selftests, spanning netif discovery/creation, VRFs, VLANs, tunnels, sysctl/MTU save-restore, tc/ethtool/stat helpers, tcpdump capture, multicast payload generation, and generic ping/mirror/learning/flood tests; important symbols/config are `NETIFS`, `TARGETS`, `simple_if_*`, `vrf_*`, `tunnel_*`, `vlan_*`, `forwarding_*`, `mirror`-adjacent capture helpers, and the many environment toggles like `NETIF_CREATE`, `TC_FLAG`, `REQUIRE_MZ`; it depends on the parent selftests `../lib.sh` for result bookkeeping primitives and on external tools such as `ip`, `tc`, `jq`, `mausezahn`, `tcpdump`, and optionally `teamd`/`smcrouted`; study notes: it is extremely stateful and global-variable driven, so cleanup symmetry is critical, and many downstream scripts implicitly depend on global names like `h1`, `h2`, `swp1`, `swp2`.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/lib_sh_test.sh`
Purpose: selftest for the shell result/status machinery exposed through sourced libs, specifically `RET`, `retmsg`, and `EXIT_STATUS` behavior across pass/fail/xfail/skip combinations; important symbols are the fake test helpers (`tpass`, `tfail`, `txfail`, `pass`, `fail`, `xfail`, `skip`, `slow_xfail`) and the verification drivers `ret_subtest()` and `exit_status_subtest()`; it depends on `lib.sh` for `tests_run`, `check_err`, logging, and ksft status codes; integration role is meta-validation of the harness contract rather than networking.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/local_termination.sh`
Purpose: comprehensive receive-side acceptance test for local termination of unicast, multicast, link-local, and PTP traffic across standalone, bridged, VLAN, and stacked-VLAN topologies; important symbols/config are the large packet fixtures (`PTP_*`, `LINK_LOCAL_*`), `run_test()`, `check_rcv()`, `mc_join()/mc_send()`, and scenario builders like `standalone`, `test_bridge`, `test_vlan`, and `vlan_over_bridge`; it depends on `lib.sh` for VRF, tcpdump, multicast tools, raw send support, and capability probing such as `has_unicast_flt`; study notes: expectations intentionally vary with hardware unicast filtering and bridge mode, and unknown multicast checks are explicitly marked `xfail`, so this file encodes both intended behavior and known deviations.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/min_max_mtu.sh`
Purpose: validates device-advertised `min_mtu`/`max_mtu` limits and verifies real traffic at those boundaries on a simple VLAN topology; key symbols are `min_max_mtu_get_if()`, `ensure_compatible_min_max_mtu()`, `mtu_set_all_if()`, and per-protocol ping size derivations; it depends on `lib.sh` for VRFs, VLANs, `mtu_set/restore`, and ping helpers; study notes: it skips IPv6 minimum-MTU traffic because IPv6 has a stricter floor, and it assumes all involved lower/upper devices expose compatible min/max values before traffic checks.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre.sh`
Purpose: base mirror-to-GRE regression test for `tc action mirred egress mirror` toward `gretap` and `ip6gretap`, including MAC-envelope validation and dual-span coexistence; important symbols are `test_{gretap,ip6gretap}`, `test_span_gre_mac()`, and `test_two_spans()`; it depends on `mirror_lib.sh`, `mirror_gre_lib.sh`, and `mirror_gre_topo_lib.sh` for topology, capture, and mirror helpers; integration role is the canonical GRE mirror scenario that other specialized mirror tests mutate.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bound.sh`
Purpose: tests mirroring to GRE devices bound to a dummy underlay device in a separate overlay VRF, exercising overlay/underlay routing separation; key symbols are `switch_create()` with `ul`, `vrf-ol`, and `tunnel_create ... dev ul`, plus the standard `full_test_span_gre_dir()` calls; it depends on the mirror helper libraries and `lib.sh` VRF/tunnel primitives; study note: it is explicitly checking that tunnel offload still works when route resolution happens in a different VRF than the mirrored traffic domain.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1d.sh`
Purpose: verifies GRE mirroring when the underlay next hop resolves through a VLAN-unaware bridge; important config is the added `br2`, direct host routes via `br2`, and permanent neighbor entries in the tests; it depends on the standard mirror GRE topology plus `mirror_*` helpers; risk/study note: success depends on bridge L2 forwarding for the remote endpoint rather than a plain L3 device, so neighbor priming is made explicit.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1d_vlan.sh`
Purpose: variation of the 802.1d bridge underlay case where the egress path is a VLAN device, with extra tests for STP state sensitivity; important symbols are `vlan_create $swp3 555`, `full_test_span_gre_dir_vlan()`, and `full_test_span_gre_stp()`; it depends on the same mirror helper stack; study notes: comments acknowledge neighbor validity races after mirror installation and work around them with permanent neighbor entries before STP checks.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1q.sh`
Purpose: GRE mirror test where the underlay route resolves through a VLAN-aware bridge with PVID/VLAN membership configuration; key config is `bridge vlan add dev br1 vid 555 pvid untagged self`, host-side `h3.555`, and static neighbor priming; it depends on `mirror_gre_topo_lib.sh` and mirror helpers; integration role is to prove mirror offload survives bridge VLAN filtering in the underlay.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1q_lag.sh`
Purpose: GRE mirror test where the underlay egress is a team/LAG inside a VLAN-aware bridge, checking slave failover behavior; important symbols are `team_create lag loadbalance`, `test_lag_slave()`, ARP priming via `$ARPING`, and trap filters on `h3/h4`; it depends on `teamd`, `mirror_lib.sh`, and `mirror_gre_lib.sh`; study note: it models connectivity loss by administratively dropping slaves and expects mirrored traffic to follow the surviving path or stop entirely.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_changes.sh`
Purpose: mutation test for mirror-to-GRE state changes, covering TTL updates, tunnel/device down-up, wrong remote address, tunnel deletion/recreation, and underlay route removal; important symbols are `test_span_gre_{ttl,tun_up,egress_up,remote_ip,tun_del,route_del}` and direct `ip link set dev $tundev type ...` reconfiguration; it depends on the standard mirror GRE topology and helpers; study notes: tunnel recreation explicitly requires mirror reinstall because the tc mirror target does not auto-rebind to a deleted/recreated netdevice.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_flower.sh`
Purpose: tests selective GRE mirroring driven by flower destination-IP matches instead of `matchall`; important config is the extra IPs on `h1`/`h2`, `full_test_span_gre_dir_acl()`, and filter rules like `protocol ip flower dst_ip ...`; it depends on mirror GRE topology and common mirror helpers; integration role is verifying ACL-conditioned mirroring and non-mirroring paths in the same topology.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_lag_lacp.sh`
Purpose: GRE mirror test where both underlay ends use LACP teams rather than simple links, checking txability changes when team membership changes; important symbols are `team_create lag1/lag2 lacp`, `test_lag_slave()`, and recreation of H3’s team after each case; it depends on `teamd`, `mirror_lib.sh`, and basic `lib.sh` helpers; study note: comments call out mlxsw-style bottom-up constraints, which explains the tear-down/recreate sequence instead of reusing the same team device.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_lib.sh`
Purpose: shared convenience layer for GRE mirror tests, mapping generic mirror helpers onto GRE-specific device naming (`h3-$tundev`) and adding VLAN/STP variants; important symbols are `quick_/fail_/full_test_span_gre_dir*` and `full_test_span_gre_stp*`; it depends on `mirror_lib.sh` and implicitly on globals such as `h1`, `h2`, `h3`, and `swp1`; study note: this file is mostly naming/adaptation glue, so correctness hinges on consistent topology conventions across callers.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_neigh.sh`
Purpose: validates that mirror-to-GRE updates correctly after the remote neighbor entry starts invalid and is later deleted/relearned; key logic is `ip neigh replace ... 00:11:22:33:44:55`, mirror install, expected failure, neighbor delete, then expected success; it depends on the standard GRE mirror topology and common helpers; integration role is neighbor-resolution lifecycle coverage.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_nh.sh`
Purpose: checks GRE mirror behavior when the remote tunnel endpoint is reachable through a next-hop route rather than directly attached; important config is extra addresses on `$swp3/$h3`, `gt4/gt6` local IP assignment, and explicit route insertion for the IPv4 case; it depends on the standard GRE mirror topology plus rp_filter sysctl control from `lib.sh`; study note: IPv6 lacks the “start failing then add route” subtest because the comment explains a local-address routing limitation.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_topo_lib.sh`
Purpose: topology library extending the generic mirror topology with source and sink GRE devices on the switch and H3; important symbols are `mirror_gre_topo_{h3,switch}_{create,destroy}` and the `gt4/gt6` plus `h3-gt4/h3-gt6` tunnel setup; it depends on `mirror_topo_lib.sh` and `lib.sh` tunnel helpers; integration role is the reusable baseline for most GRE mirror scripts.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_vlan.sh`
Purpose: tests mirror-to-GRE when the underlay route points at a VLAN device rather than a plain port; important config is manual creation of `$swp3.555`/`$h3.555`, host routes through that VLAN, and the standard `full_test_span_gre_dir()` checks; it depends on GRE mirror topology plus common mirror helpers; study note: only `gretap` is covered here, not `ip6gretap`.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_vlan_bridge_1q.sh`
Purpose: rich GRE mirror test for VLAN devices layered on a VLAN-aware bridge, covering normal forwarding, forbidden CPU VLAN, forbidden egress VLAN, untagged egress, FDB roaming, and STP changes; important symbols are `br1.555`, `test_span_gre_{forbidden_cpu,forbidden_egress,untagged_egress,fdb_roaming}`, and temporary rp_filter relaxation; it depends on `mirror_gre_topo_lib.sh`, `mirror_gre_lib.sh`, `mirror_lib.sh`, and ARP priming; study notes: this is one of the most behavior-dense scripts in the subset and encodes several bridge/VLAN control-plane assumptions explicitly.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_lib.sh`
Purpose: generic mirror test helper library, providing tc mirror install/uninstall, basic IPv4/IPv6 packet generation, and directional span verification for raw and VLAN-encapsulated cases; important symbols are `mirror_install()`, `mirror_uninstall()`, `mirror_test()`, `do_test_span_dir_ips()`, and VLAN capture helpers; it depends on `lib.sh` capture/stat primitives and on globals like `h1`, `h2`, `swp1`; visible risk: `mirror_uninstall()` ignores its `from_dev` argument and always deletes from `$swp1`, which is fine for current callers but makes the API misleading.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_topo_lib.sh`
Purpose: generic three-host mirror topology library used by both GRE and VLAN mirror tests; important symbols are `mirror_topo_{h1,h2,h3,switch}_{create,destroy}` and the bridge `br1` with `tc qdisc add dev $swp1 clsact`; it depends on `lib.sh` for simple interface/VRF helpers; integration role is a minimal reusable L2 domain with one capture host off the switch.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_vlan.sh`
Purpose: tests mirroring to a VLAN device, including a case where mirrored traffic itself is already VLAN tagged on the source path; important symbols are `test_vlan_dir()` and `test_tagged_vlan_dir()`, with capture on `$h3.555` and source traffic on `h1/h2.111`; it depends on `mirror_lib.sh`, `mirror_topo_lib.sh`, and `lib.sh` VLAN helpers; study note: the tagged test distinguishes original VLAN `111` from transport VLAN `555` and expects only the source tag to appear in the mirrored packet stream.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/no_forwarding.sh`
Purpose: negative test ensuring no forwarding occurs between standalone ports, ports in different bridges, or ports in one bridge with different PVIDs; important symbols are the packet send helpers, `vids` stress set, `run_test()`, and `check_rcv()` which always expects absence; it depends on `lib.sh` for tcpdump, pings, VLAN creation, and LL address lookup; study notes: the script is intentionally broad, sending non-IP, IPv4, IPv6, multicast, broadcast, and many VLAN-tagged cases, so runtime is higher but coverage is strong.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_dsfield.sh`
Purpose: tc `pedit` selftest for IPv4 TOS / IPv6 traffic-class rewriting of DSCP and ECN bits on ingress and egress; important symbols are `do_test_pedit_dsfield*`, the `flower action pedit ex munge ...` rules, and ingress probes on `$h2`; it depends on `lib.sh` for topology and `tc_common.sh` for rule-hit polling; study notes: the script deliberately starts packets with TOS `0x7d` so zero-setting of subfields is observable, and it disables bridge netfilter when present to avoid interference.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_ip.sh`
Purpose: tc `pedit` test for IPv4 and IPv6 source/destination address rewrites on a simple bridged path; important symbols are `do_test_pedit_ip()`, `do_test_pedit_ip4()`, and `do_test_pedit_ip6()`, with probes matching rewritten `src_ip`/`dst_ip`; it depends on `lib.sh` and `tc_common.sh`; integration role is basic L3-header rewrite validation under both ingress and egress tc hooks.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_l4port.sh`
Purpose: tc `pedit` test for UDP/TCP source and destination port rewrites on IPv4 packets; important symbols are `do_test_pedit_l4port_one()` and the parameter sweep over ports `1`, `11111`, and `65535`; it depends on `lib.sh` and `tc_common.sh` with the same simple bridge topology used by the other pedit scripts; study note: there is an unused `ping_ipv6()` helper, but `ALL_TESTS` only covers IPv4 reachability plus L4 port edits.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/q_in_vni.sh`
Purpose: complex Q-in-VNI selftest that combines 802.1ad bridging, VxLAN, remote namespaces, and per-tenant inner VLAN subinterfaces, currently only exercising IPv4 reachability; important symbols/config are `VXPORT`, `switch_create()` with `vx100`, `bridge fdb append ... dst ...`, `ns_init_common()`, and the nested `w2.{10,20}` remote host layout; it depends on `lib.sh` for VRFs, VLANs, VxLAN-adjacent commands, namespace execution, and forwarding enablement; study note: the default `ALL_TESTS` only includes `ping_ipv4`, so this file is mostly topology scaffolding for a larger potential suite.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/q_in_vni_ipv6.sh`
Purpose: IPv6 version of the Q-in-VNI topology, using IPv6 underlay and overlay addressing but the same 802.1ad + VxLAN + namespace structure; important symbols mirror the IPv4 file, with `udp6zerocsum{rx,tx}` options on `vx100` and `ping_ipv6()` as the active test; it depends on `lib.sh` in the same way, especially `in_ns` and interface/VRF helpers; study note: this is effectively the IPv6 topology twin, useful for comparing underlay-specific assumptions such as FDB destinations and route programming.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router.sh`
Purpose: routed-path selftest covering normal IPv4/IPv6 forwarding plus edge cases such as class-E source addresses, multicast MAC mismatch, source-equals-destination, and IPv4 link-local source/destination behavior; important symbols are manual `vrf-h1/vrf-h2` setup, `router_create()`, `start_mcd()/kill_mcd()`, and the specialized tests using tc egress probes on `$rp2`; it depends on `lib.sh`, `tc_common.sh`, and multicast control tools `smcrouted`/`smcroutectl`; study notes: several tests temporarily disable rp_filter to isolate pure forwarding behavior, and `kill_mcd()` uses `pkill $MCD`, which is coarse-grained if multiple daemons exist.
