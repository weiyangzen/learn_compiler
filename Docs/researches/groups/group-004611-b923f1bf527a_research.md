## `sources/bpf-next/tools/testing/selftests/drivers/net/microchip/ksz9477_qos.sh`
- Purpose: Microchip KSZ QoS selftest for port default priority, apptrust ordering (`dscp`, `pcp`, `pcp dscp`), and the global DSCP map, using a 4-port bridge topology with no host IP assignment to keep counters clean.
- Key symbols/config: `run_test()` is the core oracle; it derives expected internal priority from apptrust state, then validates packet/byte deltas plus `rx_hi` / `tx_hi` ethtool counters. DSCP map management is split across `get_dscp_prios()`, `init_dscp_prios()`, `set_and_verify_dscp()`, and `restore_priorities()`.
- Dependencies/integration: pulls in `tc_common.sh` and `lib.sh`, requires `jq`, `mausezahn`, `dcb`, `ip`, and ethtool stats helpers. It integrates with the generic selftests harness via `ALL_TESTS`, `setup_prepare`, `cleanup`, `tests_run`.
- Risks/study notes: behavior is explicitly tied to undocumented KSZ “high priority” thresholds and byte counters that include/exclude FCS differently, so the `ETH_FCS_LEN` adjustment is central. Several waits are hard-coded (`sleep 6`), so timing sensitivity is part of the test design.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/blackhole_routes.sh`
- Purpose: verifies blackhole routes are offloaded and packets are dropped in ASIC rather than trapped to the kernel.
- Key symbols/config: `blackhole_ipv4()` / `blackhole_ipv6()` install a blackhole route, add a `skip_hw` flower rule on `rp1` ingress, wait for route offload, then assert ping fails while the software-only filter sees zero packets.
- Dependencies/integration: uses forwarding/VRF helpers from `tc_common.sh` and `lib.sh`; relies on `busywait`, `wait_for_offload`, `ping_do`, `tc_check_packets`.
- Risks/study notes: the test proves “not dropped by kernel” indirectly via absence of kernel trap traffic on `rp1`; correctness depends on offload marking being visible before traffic is sent.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_linecard.sh`
- Purpose: covers devlink line card lifecycle: unprovision, provision as `16x100G`, and activate.
- Key symbols/config: state polling is built around `lc_state_get()`, `lc_wait_until_state_changes()`, `lc_wait_until_state_becomes()`, and `lc_port_count_get()`. `supported_types_check()`, `ports_check()`, and nested `devlink dev info` checks validate both provisioning metadata and resulting port instantiation.
- Dependencies/integration: depends on `lib.sh` and `devlink_lib.sh`, heavy `jq` parsing, and `DEVLINK_DEV`. `LC_SLOT` is mandatory in `setup_prepare()`.
- Risks/study notes: this script is timeout-driven (`PROV_UNPROV_TIMEOUT`, `ACTIVATION_TIMEOUT`) and assumes state strings returned by `devlink lc show` stay stable. It is also unusual in that `NUM_NETIFS` is set late because ports do not exist at script start.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap.sh`
- Purpose: stress test for trap handling during device teardown/reload while a trap is actively firing.
- Key symbols/config: `dev_del_test()` sends endless multicast-source traffic from `$h1`, forces trap action `trap` for `source_mac_is_multicast`, then repeatedly `devlink_reload`s and rebuilds topology.
- Dependencies/integration: uses `tc_common.sh`, `lib.sh`, `devlink_lib.sh`; depends on `MZ`, `devlink_trap_action_set()`, `devlink_reload()`, and harness setup/cleanup helpers.
- Risks/study notes: the test’s value is in exercising teardown races, not precise counter assertions. The long `sleep 20` after reload is a deliberate synchronization point and likely a runtime bottleneck.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_acl_drops.sh`
- Purpose: validates ACL drop traps for ingress and egress `flow_action_drop`.
- Key symbols/config: each test installs a “pass” filter for observability plus a lower-priority drop rule, starts continuous traffic, then uses `devlink_trap_drop_test()` against either `ingress_flow_action_drop` or `egress_flow_action_drop`.
- Dependencies/integration: depends on bridge topology helpers, `tc` clsact on both switch ports, and devlink trap helpers from `devlink_lib.sh`.
- Risks/study notes: behavior hinges on filter ordering/handles (`101`, `102`) and continuous Mausezahn traffic. Cleanup is partly delegated to `devlink_trap_drop_cleanup()`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_control.sh`
- Purpose: broad catalog test for control-plane traps, mapping named traps to crafted packet stimuli.
- Key symbols/config: most functions are thin wrappers over `devlink_trap_stats_test()`. Packet generation is encoded in helper payload builders such as `lacp_payload_get()`, `lldp_payload_get()`, `mld_payload_get()`, `icmpv6_header_get()`, `ipv4_router_alert_get()`, and `ipv6_router_alert_get()`. `ptp_*` tests are gated by `mlxsw_only_on_spectrum`.
- Dependencies/integration: sources `lib.sh`, `devlink_lib.sh`, and local `mlxsw_lib.sh`; relies heavily on `MZ`, `mac_get`, and routing topology setup.
- Risks/study notes: this file is valuable as a trap-name-to-packet cookbook. It also contains several hand-built hex payloads and some visible argument typos in a few UDP generators, so it is a good candidate for careful audit if a specific trap case behaves oddly.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l2_drops.sh`
- Purpose: validates L2 drop traps under bridge conditions.
- Key symbols/config: covers `source_mac_is_multicast`, `vlan_tag_mismatch`, `ingress_vlan_filter`, `ingress_spanning_tree_filter`, `port_list_is_empty`, `port_loopback_filter`, and `locked_port`. The common pattern is “force drop condition, assert trap/drop, remove condition, assert forwarding resumes”.
- Dependencies/integration: uses bridge + clsact topology from `tc_common.sh`/`lib.sh`, and devlink trap helpers from `devlink_lib.sh`.
- Risks/study notes: the script mutates bridge state deeply (`flood`, `mcast_flood`, STP state, `locked`, learning, FDB entries), so restoration order matters. The `locked_port_*` tests are especially useful for understanding bridge locked-port semantics as surfaced through devlink traps.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l3_drops.sh`
- Purpose: exercises L3 drop traps for malformed or forbidden routed traffic.
- Key symbols/config: `ping_check()` first proves normal forwarding is not spuriously trapped. Individual tests cover non-IP frames, unicast DIP over multicast DMAC, loopback src/dst, multicast src, limited broadcast src, corrupted IP headers, reserved IPv6 multicast scopes, blackhole routes/nexthops, and transient ingress/egress RIF disable cases.
- Dependencies/integration: uses router topology plus `tc` filters, raw payload constructors (`ipv4_payload_get()`, `ipv6_payload_get()`), and devlink trap helpers.
- Risks/study notes: several tests depend on transient state during RIF teardown (`irif_disabled_test()`, `erif_disabled_test()`), which makes them timing-sensitive. Hand-built packets and visible small typos make this a high-value audit target.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l3_exceptions.sh`
- Purpose: validates exception traps that should punt traffic for CPU handling or ICMP generation.
- Key symbols/config: tests MTU-too-small, TTL-too-small, multicast RPF failure, reject routes, unresolved neighbors, and IPv4/IPv6 LPM misses. `start_mcd()` / `kill_mcd()` bring up multicast routing support for RPF tests.
- Dependencies/integration: requires multicast daemons (`$MCD`, `$MC_CLI`), `lib.sh`, `tc_common.sh`, `devlink_lib.sh`, plus the routed topology.
- Risks/study notes: many assertions are based on observing returned ICMP packets via `tc` on `$h1`. The file also contains a visible variable mismatch in `__invalid_nexthop_test()` (`$flags` is used without being defined locally), so this script merits extra scrutiny if reused.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_policer.sh`
- Purpose: tests devlink trap policer limits and live policing behavior on the `blackhole_route` trap.
- Key symbols/config: `rate_limits_test()` / `burst_limits_test()` validate API bounds; `__rate_test()` measures received trap PPS and policer drop PPS; `__burst_test()` checks bounded burst admission. Group `l3_drops` is dynamically bound/unbound to a policer.
- Dependencies/integration: uses `adf_*` VRF/helpers and the defer framework from shared libs, plus `devlink_trap_rx_packets_get()` and `devlink_trap_policer_rx_dropped_get()`.
- Risks/study notes: long sampling windows (`sleep 10`) and traffic generation rate assumptions dominate runtime. This file is a strong example of the newer deferred-cleanup style used in some mlxsw tests.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_ipip.sh`
- Purpose: tests `decap_error` tunnel exception handling for GRE/IPIP-over-IPv4.
- Key symbols/config: `ipip_payload_get()` builds raw GRE + inner IPv4 bytes; `ecn_decap_test()` validates ECN decap errors; `no_matching_tunnel_test()` covers source-IP and GRE-key mismatches. The test recreates the GRE tunnel midway to switch between keyed and unkeyed expectations.
- Dependencies/integration: uses routed underlay plus tunnel helpers (`tunnel_create`, `tunnel_destroy`) and devlink trap exception helpers.
- Risks/study notes: correctness depends on exact raw header encoding and the absence of any matching decapped egress packet on `$swp1`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_ipip6.sh`
- Purpose: IPv6-underlay variant of the GRE decap-error test.
- Key symbols/config: same structure as the IPv4 version, but `ipip_payload_get()` emits inner IPv6 bytes and outer traffic is sent with `-6` / `next=47`.
- Dependencies/integration: same tunnel and devlink helper stack; topology uses `ip6gre` with `ttl inherit`.
- Risks/study notes: as with the IPv4 variant, this is a raw-packet conformance test; small encoding errors will invalidate the scenario.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_vxlan.sh`
- Purpose: tests VXLAN `decap_error` exceptions and `overlay_smac_is_mc` drops over IPv4.
- Key symbols/config: payload builders encode full VXLAN frames: `ecn_payload_get()`, `reserved_bits_payload_get()`, `short_payload_get()`, `mc_smac_payload_get()`. `decap_error_test()` covers ECN mismatch, reserved bits, and truncated inner packet; `overlay_smac_is_mc_test()` checks multicast overlay source MAC handling.
- Dependencies/integration: bridge + VXLAN topology, `VXPORT` env, clsact on `$swp1`, and devlink trap drop/exception helpers.
- Risks/study notes: this file is effectively a protocol fuzzer for specific parser conditions. The short-packet case deliberately uses `skip_hw` because there may be no parsable inner frame.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_vxlan_ipv6.sh`
- Purpose: IPv6-outer VXLAN version of the decap-error and overlay multicast-SMAC tests.
- Key symbols/config: same pattern as the IPv4 file, but the payload builders emit inner IPv6 and the outer tunnel uses IPv6 UDP with zero-checksum options.
- Dependencies/integration: same devlink/tc helper model, with `protocol ipv6` flower matching.
- Risks/study notes: useful for studying how the same parser/error cases are duplicated across outer-IP families.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/egress_vid_classification.sh`
- Purpose: verifies post-routing egress VLAN classification and ordering of `{Port,VID}->FID` versus `{RIF,Port}->VID` programming.
- Key symbols/config: `bridge_rif_add()` uses `devlink_resource_occ_get rifs` to assert a RIF allocation. `port_vid_map_rif()` and `rif_port_vid_map()` differ only in whether the bridge RIF or the `swp1.10` mapping is created first.
- Dependencies/integration: uses VRFs, bridge/VLAN subinterfaces, tc egress checking on `$swp1`, and `devlink_lib.sh`.
- Risks/study notes: the test avoids a first software-forwarded packet by preinstalling neighbors. It is a good targeted study of ordering-dependent hardware programming.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ethtool_lanes.sh`
- Purpose: checks ethtool `lanes` negotiation in both autoneg and forced modes.
- Key symbols/config: `setup_prepare()` first confirms the driver even exposes `Lanes:`. `autoneg()` and `autoneg_force_mode()` iterate supported `(speed, lanes)` pairs derived from `dev_linkmodes_params_get()`, then verify the negotiated lane count via `check_lanes()`.
- Dependencies/integration: depends on `ethtool_lib.sh`, `busywait`, and direct `ethtool -s` operations.
- Risks/study notes: unsupported-lane testing is negative-API coverage. The implementation is compact but slightly rough around variable usage, so this is more of a behavioral than stylistic reference.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/extack.sh`
- Purpose: negative tests for operations expected to emit mlxsw extended-ack errors.
- Key symbols/config: covers `NETDEV_PRE_UP` rejection for VXLAN TTL mismatch, VXLAN VLAN mapping without `noudpcsum`, bridge creation with unsupported VXLAN settings, and the “only one VLAN-aware bridge” restriction.
- Dependencies/integration: only uses `lib.sh` plus raw `ip link` / `bridge` commands, with stderr grep for `mlxsw_spectrum`.
- Risks/study notes: brittle by design with respect to extack text changes, but useful for documenting unsupported configuration rules enforced by the driver.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/fib.sh`
- Purpose: top-level FIB offload API test wrapper that runs shared IPv4/IPv6 route tests inside a dedicated network namespace.
- Key symbols/config: most functions are thin wrappers over `fib_offload_lib.sh`; the locally implemented `ipv4_local_replace()` and `ipv6_local_replace()` test precedence between local-table and main-table routes.
- Dependencies/integration: depends on `devlink_lib.sh`, `fib_offload_lib.sh`, `devlink dev reload ... netns`, and namespace-scoped sysctls `fib_notify_on_flag_change`.
- Risks/study notes: this is primarily orchestration. The two-pass execution with `fib_notify_on_flag_change` set to `1` and `0` broadens coverage of notification paths.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/fib_offload.sh`
- Purpose: validates visible IPv6 route offload indication (`offload` flag) for single-path and multipath routes, including replace/share/rate scenarios.
- Key symbols/config: `ipv6_offload_check()` is the central probe. Tests cover metric precedence, append/replace behavior, nexthop-group sharing, and large-scale route installation in `ipv6_route_rate()`.
- Dependencies/integration: uses `lib.sh` and `devlink_lib.sh`, but mostly interacts via `ip -6 route` and link-local topologies.
- Risks/study notes: `ipv6_route_rate()` appears to contain a visible typo (`nums_nhs` vs `num_nhs`) in its total calculation. Offload probing is grep-based and lightly synchronized (`sleep .1`), so races are part of the design envelope.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/hw_stats_l3.sh`
- Purpose: minimal wrapper to test L3 hardware stats monitor support on a no-cable port.
- Key symbols/config: `l3_monitor_test()` delegates entirely to `hw_stats_monitor_test $swp l3`.
- Dependencies/integration: depends on `NETIF_NO_CABLE` and `lib.sh`.
- Risks/study notes: almost all logic lives in shared helpers; this file is best read as a registration stub.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_1d.sh`
- Purpose: tests ingress routing over an 802.1D bridge and whether RIF creation order affects hardware forwarding.
- Key symbols/config: `bridge_rif_add()` tracks RIF resource occupancy; `port_vid_map_rif()` and `rif_port_vid_map()` exercise “mapping first” vs “RIF first”.
- Dependencies/integration: VRF/bridge/VLAN setup from shared libs, `tc` egress check on `$swp3`, and `devlink_resource_occ_get`.
- Risks/study notes: this is the ingress-side counterpart to the egress-VID classification test. It deliberately suppresses auto IPv6 link-local generation on the bridge to control when the RIF exists.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_1q.sh`
- Purpose: analogous ingress RIF ordering test for 802.1Q bridge/SVI configuration.
- Key symbols/config: `vid_map_rif()` adds bridge VID membership before the bridge VLAN RIF; `rif_vid_map()` notes that 802.1Q cannot truly create a second VID->FID map, so it instead validates adding a port after the RIF exists.
- Dependencies/integration: same shared bridge/VRF/devlink/tc stack as the 1D version.
- Risks/study notes: the comments are important here because the second scenario is intentionally weaker than the 1D equivalent.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_vxlan.sh`
- Purpose: validates routing after VXLAN decapsulation and the ordering of VNI->FID mapping versus RIF creation.
- Key symbols/config: bridge `br1` plus `vx4001`, VRF `vrf-green`, SVI `vlan10`, and transient `vlan4001` RIF created by `vlan_rif_add()`. `payload_get()` crafts VXLAN inner IPv4 traffic aimed at `$h1`.
- Dependencies/integration: depends on bridge/VXLAN helpers, devlink RIF occupancy, Mausezahn, and tc egress checking on `$swp1`.
- Risks/study notes: `rp_filter` is disabled globally because decap/routing would otherwise be rejected. This file is a dense example of overlay-decapsulation feeding L3 offload.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mirror_gre.sh`
- Purpose: mlxsw-specific GRE mirror offload tests built on the common gretap mirror topology.
- Key symbols/config: adds two failure topologies: `setup_keyful()` for keyed `ip6gretap` and `setup_soft()` for an unsupported soft-device underlay. `test_tos_fixed()` and `test_ttl_inherit()` prove unsupported tunnel attributes veto offload until restored.
- Dependencies/integration: relies on `mirror_lib.sh`, `mirror_gre_lib.sh`, and `mirror_gre_topo_lib.sh`.
- Risks/study notes: the interesting part is offload eligibility, not packet semantics. The actual pass/fail mechanics are abstracted into `quick_test_span_gre_dir()` / `fail_test_span_gre_dir()`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mirror_gre_scale.sh`
- Purpose: reusable scale harness for large numbers of IPv6 GRE mirror destinations and matching flower mirror rules.
- Key symbols/config: `mirror_gre_tunnels_create()` builds per-destination addresses, tunnels, and a batch tc file; `mirror_gre_test()` installs capture on each sink tunnel and verifies mirroring.
- Dependencies/integration: sources `mirror_lib.sh` directly and expects the broader mirror test environment to provide `NETIFS`, VRFs, capture helpers, and `check_err_fail`.
- Risks/study notes: this is a library file, not a standalone test runner. It stresses configuration scale and tc batch insertion rather than one specific protocol edge case.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mlxsw_lib.sh`
- Purpose: small local helper library for chip identification and feature gating.
- Key symbols/config: derives `MLXSW_CHIP` and `MLXSW_SPECTRUM_REV` from `devlink dev info`; exposes `mlxsw_on_spectrum()`, `mlxsw_only_on_spectrum()`, and `mlxsw_max_descriptors_get()`.
- Dependencies/integration: depends on `DEVLINK_DEV`, `jq`, and `log_test_xfail` from surrounding harness code.
- Risks/study notes: revision parsing assumes the driver string format `mlxsw_spectrum*`. The descriptor-capacity table is hard-coded and feeds later resource-stress tests.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/one_armed_router.sh`
- Purpose: tests “one-armed router” behavior where forwarding should remain in hardware while packets are also trapped for loopback/redirect handling.
- Key symbols/config: bridge `br0` holds both subnets. `fwd_mark_ipv4()` / `fwd_mark_ipv6()` install software-only and hardware-only flower counters to distinguish trapping, software forwarding, and hardware forwarding.
- Dependencies/integration: uses routed bridge topology from shared libs plus `tc_common.sh`.
- Risks/study notes: disabling `accept_redirects` avoids host-stack side effects. The test is valuable because it asserts simultaneous trap + ASIC forward semantics.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/pci_reset.sh`
- Purpose: verifies PCI reset support and that a reset actually recreates the port netdevice.
- Key symbols/config: checks that `DEVLINK_DEV` is PCI-backed, `reset_method` exists and equals `bus`, captures `ifindex` before/after writing `1` to `/sys/bus/pci/devices/$bdf/reset`.
- Dependencies/integration: uses `devlink_lib.sh`, `ip -j`, `jq`, and `udevadm settle`.
- Risks/study notes: hardware reset is inherently disruptive. The validation signal is netdevice recreation (`ifindex` change), not deeper datapath testing.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_range_occ.sh`
- Purpose: checks that equivalent source/destination port-range matches share the same hardware range registers across IPv4/IPv6 and TCP/UDP.
- Key symbols/config: `port_range_occ_get()` reads devlink resource occupancy for `port_range_registers`; the test adds four flower rules and expects occupancy to rise by exactly two.
- Dependencies/integration: uses `devlink_lib.sh`, clsact on a single switch port, and tc flower offload.
- Risks/study notes: this is a pure resource-accounting test. It assumes the driver deduplicates by range value independent of protocol family and L4 protocol.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_range_scale.sh`
- Purpose: helper library for scaling tc port-range rules and verifying hardware offload counts.
- Key symbols/config: `port_range_rules_create()` emits a batch file of varying UDP destination ranges; `__port_range_test()` counts `in_hw == true` tc filters.
- Dependencies/integration: expects surrounding code to provide `NETIFS`, `check_err_fail`, and `tc_offload_check`.
- Risks/study notes: like other `*_scale.sh` helpers, this is not a standalone runner. It is oriented around bulk insertion behavior rather than datapath validation.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_scale.sh`
- Purpose: helper library for exercising physical-port resource scale via `devlink port split`.
- Key symbols/config: `split_all_ports()` discovers splittable ports and splits each by its lane count; `port_test()` compares resulting `physical_ports` resource occupancy against an expected maximum.
- Dependencies/integration: expects shared `DEVLINK_DEV`, `check_err_fail`, and cleanup orchestration from the caller.
- Risks/study notes: cleanup depends on tracking the derived split-port names in `unsplit[]`. This is a resource-occupancy helper, not a standalone test.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/q_in_q_veto.sh`
- Purpose: negative/extack test suite for unsupported 802.1ad / Q-in-Q-related configurations.
- Key symbols/config: covers creating `802.1ad` uppers on front-panel ports, bridge ports, LAGs, and bridges; enslaving devices with VLAN uppers to 802.1ad bridges; assigning IPs to 802.1ad bridges; and bridge protocol switching.
- Dependencies/integration: only `lib.sh` and standard `ip`/`bridge`/bonding operations.
- Risks/study notes: this file documents driver policy boundaries well. Many checks are extack-string based, so wording changes can break tests even if semantics stay correct.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_defprio.sh`
- Purpose: validates ingress default-priority classification for non-IP traffic using per-priority receive counters.
- Key symbols/config: `__test_defprio()` programs `dcb app ... default-prio`, sends ARP replies with Mausezahn, and checks `rx_frames_prio_$prio` counters. `test_defprio()` covers both one-to-one mappings and coexistence with an already-installed default priority.
- Dependencies/integration: uses `lib.sh`, `dcb`, `ethtool_stats_get`, `busywait`, and a simple host/switch topology.
- Risks/study notes: the test assumes exact packet counts and minimal background noise. It is narrowly focused on default-priority classification, not queue scheduling.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_dscp_bridge.sh`
- Purpose: tests DSCP-based priority mapping and DSCP rewrite across a pure L2 bridge.
- Key symbols/config: `switch_create()` installs two distinct `dcb dscp-prio` maps on ingress/egress ports. `dscp_ping_test()` computes expected ingress/egress DSCP values from a priority index and verifies both request and reply captures using `dscp_capture_install()` helpers on hosts.
- Dependencies/integration: depends on tc clsact capture helpers from `lib.sh`, Mausezahn/ping tooling, and bridge setup.
- Risks/study notes: useful as a compact end-to-end example of DSCP rewrite symmetry. The counters are exact-match based, so unrelated traffic would pollute the assertion.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_dscp_router.sh`
- Purpose: tests routed DSCP behavior with and without `net.ipv4.ip_forward_update_priority`, plus interactions with pedit and map removal.
- Key symbols/config: `reprioritize()` models kernel `rt_tos2priority`; `dscp_ping_test()` tracks request and reply DSCP transformations through the router. `test_pedit_norewrite()` proves explicit DSCP modification suppresses normal rewrite; `test_dscp_leftover()` checks cleanup when the last APP rule is removed.
- Dependencies/integration: uses routed topology, `dcb app dscp-prio`, tc capture helpers, and sysctl toggling.
- Risks/study notes: this file is a good behavioral reference for the routed DSCP pipeline. It assumes a direct DSCP<->priority mapping on both switch ports.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_ets_strict.sh`
- Purpose: performance-oriented test of strict-priority scheduling under converged load.
- Key symbols/config: H1 traffic is tagged PCP 1, H2 PCP 2, both feeding shaped egress on `$swp3`. `switch_create()` programs LLDP ETS mappings, TBF shaping, bridge topology, and devlink pool thresholds. `test_ets_strict()` uses `measure_rate()` to compare isolated and contended throughput.
- Dependencies/integration: depends on `qos_lib.sh`, `devlink_lib.sh`, `lldptool`, advanced devlink buffer/pool helpers, and the defer framework.
- Risks/study notes: this is highly environment-sensitive and tuned around throughput thresholds rather than exact packet counts. It is a strong example of combining QoS config, buffering, and traffic generation in one test.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_headroom.sh`
- Purpose: validates mlxsw headroom/buffer accounting across DCB, PFC, MTU, and tc-buffer modes.
- Key symbols/config: JSON readers `get_prio_pg()`, `get_prio_pfc()`, `get_prio_tc()`, `get_buf_size()`, `get_tot_size()` power checks across defaults, ETS, PFC delay, explicit buffer sizes, and “hidden” internal buffers exposed by SPAN.
- Dependencies/integration: uses `lib.sh`, `devlink_lib.sh`, `dcb`, tc root qdiscs, and `bail_on_lldpad`.
- Risks/study notes: assertions are tightly tied to driver accounting semantics and the distinction between visible buffer 0 and invisible/internal reservations. This is one of the richest files for studying mlxsw QoS buffer model behavior.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_lib.sh`
- Purpose: shared rate-measurement helper library for QoS tests.
- Key symbols/config: `measure_rate()` samples host and switch ethtool counters over 10-second windows until ingress exceeds a hardcoded 2 Gbps minimum, then returns ingress/egress rates. `check_rate()` is its threshold gate.
- Dependencies/integration: assumes callers provide `ethtool_stats_get`, `rate`, `humanize`, and traffic already running.
- Risks/study notes: the helper has a small diagnostic bug: `check_rate()` prints `$ir` instead of the local `$rate`. Logic is still straightforward and central to throughput-based QoS tests.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_max_descriptors.sh`
- Purpose: stress test for maximum egress descriptor usage, ensuring the driver does not over-constrain the hardware descriptor pool.
- Key symbols/config: Spectrum-2+ only via `mlxsw_only_on_spectrum 2+`. It programs large ingress/egress pools, QoS maps, ETS/TBF shaping, then sends many very small packets and estimates descriptor consumption from `tc_transmit_queue_tc_1` bytes divided by cell size. `mlxsw_max_descriptors_get()` supplies the chip-specific denominator.
- Dependencies/integration: uses `devlink_lib.sh`, local `mlxsw_lib.sh`, defer-style pool restoration, and traffic generation helpers.
- Risks/study notes: this is a saturation test with heuristic accounting, not an exact descriptor oracle. The important assertion is “at least 85% of theoretical max with no `tc_no_buffer_discard_uc_tc_1` drops.”
