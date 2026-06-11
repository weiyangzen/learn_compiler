## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_mc_aware.sh`
- Purpose: selftest for mlxsw multicast-aware QoS behavior under mixed multicast flood and tagged unicast load; verifies UC throughput degradation stays within expected bounds and that broadcast ARPs still pass during UC overload.
- Key symbols/config: `ALL_TESTS`, `h1_create`/`h2_create`/`h3_create`, `switch_create`, `run_uc_measure_rate`, `test_mc_aware`, `test_uc_aware`; uses 10K MTU, VLAN 111 with `egress-qos-map 0:1`, `tbf` on `$swp3`, `prio` qdisc mapping all priorities to band 7, and devlink pool/TC threshold tuning.
- Dependencies / study notes / risks: sources `lib.sh`, `devlink_lib.sh`, `qos_lib.sh`; relies on `start_traffic`, `measure_rate`, `ethtool_stats_get`, `bc`, and deferred cleanup. Timing and throughput assertions are hardware-sensitive, and the degradation window `15%..25%` is explicitly tied to a 200 Mbps multicast shaper assumption.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_pfc.sh`
- Purpose: validates PFC/lossless buffering by injecting a 10 MB priority-1 burst through overflow and PFC pools, then checking lossless delivery across a shaped bottleneck.
- Key symbols/config: `_500KB`, `_1MB`, `_10MB`; `switch_create` programs devlink pool sizes/types, port pool thresholds, TC-to-pool bindings, ETS qdiscs, `dcb buffer`, `dcb pfc`, per-port VLAN QoS maps, and a 200 Mbps shaper on `$swp2`; `test_qos_pfc` compares ingress/egress octets on prio 1.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib.sh`; guarded by `bail_on_lldpad`. Logic depends on `ethtool` lane count to size PG1 headroom and assumes device semantics for static/dynamic pools and PFC pause propagation.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_bridge.sh`
- Purpose: checks router-interface resource accounting when a bridge RIF is created, removed, or shifted as LAG/port master relationships change.
- Key symbols/config: `bridge_rif_add`, `bridge_rif_nomaster`, `bridge_rif_remaster`, `bridge_rif_nomaster_addr`, `bridge_rif_nomaster_port`, `bridge_rif_remaster_port`; setup builds `lag1`, `lag2`, and VLAN-aware `br1`, then uses `devlink_resource_occ_get rifs` deltas as the oracle.
- Dependencies / study notes / risks: depends on `teamd` (`REQUIRE_TEAMD=yes`), `lib.sh`, `devlink_lib.sh`, and helper `__addr_add_del`. Assertions rely on sleeps after topology changes, so test stability is tied to async RIF creation/destruction timing.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_counter_scale.sh`
- Purpose: shared helper library for RIF counter scale tests; mass-creates VLAN RIFs, enables `l3_stats`, and optionally validates counters with sampled traffic.
- Key symbols/config: `rif_counter_addr4`/`rif_counter_addr4pfx` synthesize `/30` subnets; `rif_counter_test` writes `stats set dev $h2.$i l3_stats on` to `RIF_COUNTER_BATCH_FILE`; `rif_counter_traffic_test` sends packets to descending powers of two and polls `hw_stats_get l3_stats`.
- Dependencies / study notes / risks: expects caller-supplied `NETIFS`, `MZ`, `busywait`, `check_err_fail`, and cleanup orchestration; not standalone. Batch-file creation and repeated VLAN creation can stress shell/runtime limits at high targets.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_lag.sh`
- Purpose: verifies RIF occupancy behavior for plain LAG devices when IPs are added and when member ports leave/rejoin.
- Key symbols/config: `lag_rif_add`, `lag_rif_nomaster`, `lag_rif_remaster`, `lag_rif_nomaster_addr`; setup forms `lag1`/`lag2` from two switch ports and compares `devlink_resource_occ_get rifs` before and after mutations.
- Dependencies / study notes / risks: depends on `teamd`, `lib.sh`, `devlink_lib.sh`, and `__addr_add_del`. The address-on-slave case is checking that a slave IP stays dormant until deslavement, so it is a resource-accounting regression test rather than a datapath test.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_lag_vlan.sh`
- Purpose: same resource-accounting theme as `rif_lag.sh`, but for VLAN uppers on a LAG, expecting two RIFs for `lag1.100` and `lag1.200`.
- Key symbols/config: creates `lag1.100` and `lag1.200` in `setup_prepare`; tests add/remove/remaster and the special case where a slave gets its own IP before leaving the LAG.
- Dependencies / study notes / risks: depends on `teamd`, `lib.sh`, and `devlink_lib.sh`. Occupancy math is explicit: add/remaster should change by `+2`, deslavement by `-2`, and deslavement-with-port-IP should net `-1`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profile_scale.sh`
- Purpose: shared helper for exhausting the `rif_mac_profiles` resource by creating VLAN RIFs with distinct MAC addresses.
- Key symbols/config: `rif_mac_profiles_create` batches `ip link add ... address ... type vlan` plus `address add`; `rif_mac_profile_test` queries `devlink -j resource show` and checks `.name=="rif_mac_profiles"` occupancy via `jq`.
- Dependencies / study notes / risks: standalone helper sourced by profile-specific wrappers; expects `check_err_fail`, `NETIFS`, and `DEVLINK_DEV`. MAC generation uses decimal arithmetic in byte fields (`00:$m:...`), so scale is implicitly bounded by valid test targets.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profiles.sh`
- Purpose: functional test for RIF MAC profile behavior during routed forwarding, ensuring source MAC on routed packets follows edited MAC profiles without corrupting unrelated RIFs.
- Key symbols/config: `h1_to_h2`, `h2_to_h1`, `smac_test`, `mac_profile_test`; uses `tc flower skip_sw` filters on router egress and host ingress to verify both hardware forwarding and expected source MAC after changing `$rp2` address.
- Dependencies / study notes / risks: sources `lib.sh`, `tc_common.sh`, `devlink_lib.sh`; uses VRFs, static neighbor replacement, and `MZ`. Test is skipped when `devlink_resource_size_get rif_mac_profiles` equals 1, because shared-profile behavior would not be observable.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profiles_occ.sh`
- Purpose: tests occupancy transitions for RIF MAC profiles: profile replacement, consolidation by sharing a MAC, and failure when trying to replace a shared profile while the resource is full.
- Key symbols/config: `create_max_rif_mac_profiles`, `rif_mac_profile_replacement_test`, `rif_mac_profile_consolidation_test`, `rif_mac_profile_shared_replacement_test`; uses `devlink ... rif_mac_profiles occ` as the main assertion surface.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib.sh`; disables IPv6 to avoid implicit link-local RIF creation, and performs `devlink_reload` in cleanup to clear test-created RIFs/profiles. This is strongly resource-stateful and assumes reload is safe/available.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/router_bridge_lag.sh`
- Purpose: thin mlxsw wrapper around generic `router_bridge_lag.sh`, adding a devlink reload step and custom host enslave order for a “clean slate” LAG/bridge routing test.
- Key symbols/config: defines `ALL_TESTS` entries `config_*`, `ping_ipv4`, `ping_ipv6`; implements `config_devlink_reload` and several `config_enslave_*` helpers, then sets `EXTRA_SOURCE="source $lib_dir/devlink_lib.sh"` before sourcing the generic script.
- Dependencies / study notes / risks: integration is almost entirely through the sourced `router_bridge_lag.sh`; visible file only supplies mlxsw-specific sequencing. Behavior details beyond these wrappers are intentionally outside this file.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/router_scale.sh`
- Purpose: shared scale-test helper for route offload limits, generating large batches of host routes and waiting for `offload` flags to appear.
- Key symbols/config: `ROUTER_NUM_NETIFS`, `TIMEOUT`, `router_routes_create`, `wait_for_routes`, `router_test`; writes `route add 193.x.y.z/32 dev $rp2` lines to `ROUTE_FILE` and measures deltas by grepping `ip route` output for `offload` without `offload_failed`.
- Dependencies / study notes / risks: expects caller wrappers to provide `router_get_target`; depends on `busywait`, VRF helpers, and device offload annotations. Route generation is brute-force and cleanup only removes the temp file, so callers must rely on namespace/device teardown for state reset.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rtnetlink.sh`
- Purpose: broad rtnetlink/selftest matrix for valid and invalid interface, bridge, VLAN, RIF, neighbor, nexthop, and reload scenarios, with emphasis on mlxsw acceptance/rejection and absence of kernel warnings.
- Key symbols/config: large `ALL_TESTS`; notable families include RIF lifecycle/refcount tests (`vlan_rif_refcount_test`, `subport_rif_refcount_test`), nexthop object/offload tests, bridge/VLAN deletion regressions, `bridge_locked_port_test`, and final `devlink_reload_test`.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib.sh`; relies heavily on helper predicates like `wait_for_offload`, `wait_for_trap`, `busywait`, and shelling out to `ip`, `bridge`, `vconfig`, `bond`. Many tests use asynchronous offload indication as the oracle, so flakiness risk is mostly from timing and device state carry-over.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_ets.sh`
- Purpose: mlxsw-specific driver around a generic ETS selftest, exercising offloaded ETS scheduling in hardware datapath with additional buffer-threshold tuning.
- Key symbols/config: `ALL_TESTS`, `PARENT="parent 3:3"`, `switch_create`, `collect_stats`; adds a root `tbf` bottleneck on `$swp2`, calls `ets_switch_create`, then adjusts ingress/egress devlink pool thresholds per TC to keep all DWRR classes admitted.
- Dependencies / study notes / risks: sources `sch_ets_core.sh` and `devlink_lib.sh`; requires DCB/qdisc access via `bail_on_lldpad`. Counter collection waits for qdisc parent stats to advance before reading child `.bytes`, which is important for avoiding mid-update snapshots.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_offload.sh`
- Purpose: verifies qdisc offload indication combinations on a single device, including supported ETS/PRIO/RED/TBF/FIFO trees and unsupported layouts.
- Key symbols/config: helper constructors `with_ets`, `with_prio`, `with_red`, `with_tbf`, `with_pfifo`, `with_bfifo`, `with_drr`; recursive `with_qdiscs`; `check_all_offloaded` and `check_not_offloaded`; top-level tests `test_root`, `test_port_tbf`, `test_etsprio`, `test_etsprio_port_tbf`.
- Dependencies / study notes / risks: sources only `lib.sh`; logic parses `tc` JSON/stats plus plain `tc q sh ... invisible`. Supported-vs-unsupported expectations are encoded structurally, so this file is valuable for inferring the driver’s accepted qdisc composition model.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_core.sh`
- Purpose: shared core for RED/ECN/WRED selftests, building a multi-bridge topology that forces backlog on `$swp3` and then measuring queue backlog, marks, drops, and qevents.
- Key symbols/config: topology setup in `host_create`/`switch_create`; measurement helpers like `get_qdisc_backlog`, `get_nmarked`, `build_backlog`, `check_marking`; test primitives `do_ecn_test`, `do_red_test`, `do_mc_backlog_test`, `do_mark_test`, `do_drop_test`; qevent rule installers for mirror/trap are visible.
- Dependencies / study notes / risks: sources `lib.sh`, `devlink_lib.sh`, `mlxsw_lib.sh`; relies on `MZ`, TCP/UDP traffic helpers, `busywait`, qdisc stats, ethtool stats, and devlink pool sizing. The prompt shows only a partial file ending around `qevent_rule_install_trap_fwd`, so only visible helper coverage should be trusted.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_ets.sh`
- Purpose: concrete RED/ECN test suite using an ETS or PRIO parent with two RED child qdiscs, one per VLAN-derived TC.
- Key symbols/config: `BACKLOG1=400000`, `BACKLOG2=1000000`; `install_root_qdisc`, `install_qdisc_tc0`, `install_qdisc_tc1`, and wrappers `ecn_test`, `ecn_test_perband`, `ecn_nodrop_test`, `red_test`, `mc_backlog_test`, `red_mirror_test`, `red_trap_test`, `ecn_mirror_test`.
- Dependencies / study notes / risks: sources `sch_red_core.sh`; `QDISC` defaults to `ets` but is overrideable. The backlog thresholds are intentionally separated so each TC’s RED configuration can be tested without cross-TC ambiguity.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_prio.sh`
- Purpose: trivial variant of `sch_red_ets.sh` that reruns the same RED/ECN suite with a `prio` parent instead of `ets`.
- Key symbols/config: sets `QDISC=prio` and sources `sch_red_ets.sh`.
- Dependencies / study notes / risks: all substantive logic lives in the sourced file; this wrapper exists to reuse the same workload against a different parent scheduler shape.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_root.sh`
- Purpose: RED/ECN test suite for a single root RED qdisc instead of per-band child RED qdiscs.
- Key symbols/config: `BACKLOG=300000`; `install_qdisc` attaches `red` directly under `parent 1:`; exposes `ecn_test`, `ecn_test_perband`, `ecn_nodrop_test`, `red_test`, `mc_backlog_test`, `red_mirror_test`.
- Dependencies / study notes / risks: sources `sch_red_core.sh`; only VLAN/TC 10 is exercised because there is one root RED instance. This is the simplest reference when studying backlog/mark/drop helper behavior.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_ets.sh`
- Purpose: mlxsw wrapper for a generic ETS+TBF selftest, forcing hardware-only validation.
- Key symbols/config: defines `sch_tbf_pre_hook()` to call `bail_on_lldpad`, sets `TCFLAGS=skip_sw`, then sources `$lib_dir/sch_tbf_ets.sh`.
- Dependencies / study notes / risks: visible file is only a hook/parameter shim; all actual qdisc and traffic logic is external to the sourced forwarding test.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_prio.sh`
- Purpose: same wrapper pattern as above, but for PRIO+TBF selftests.
- Key symbols/config: `sch_tbf_pre_hook`, `TCFLAGS=skip_sw`, source of `$lib_dir/sch_tbf_prio.sh`.
- Dependencies / study notes / risks: thin integration layer only; ensures mlxsw runs the generic suite in offload-only mode and aborts if `lldpad` blocks DCB/qdisc configuration.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_root.sh`
- Purpose: wrapper for root-TBF selftests in offloaded mlxsw mode.
- Key symbols/config: same pattern: pre-hook with `bail_on_lldpad`, `TCFLAGS=skip_sw`, then source `$lib_dir/sch_tbf_root.sh`.
- Dependencies / study notes / risks: no standalone logic beyond selecting mlxsw execution conditions.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sharedbuffer.sh`
- Purpose: validates devlink shared-buffer occupancy reporting for physical ingress pool/TC and CPU egress pool/TC by sending a single packet and snapshotting max occupancy.
- Key symbols/config: constants `SB_POOL_ING`, `SB_POOL_EGR_CPU`, `SB_ITC_CPU_IP`, `SB_ITC_CPU_ARP`, `SB_ITC`; helpers `sb_occ_pool_check`, `sb_occ_itc_check`, `sb_occ_etc_check`; tests `port_pool_test`, `port_tc_ip_test`, `port_tc_arp_test`.
- Dependencies / study notes / risks: sources forwarding `lib.sh`, `devlink_lib.sh`, and `mlxsw_lib.sh`; relies on `devlink sb occupancy clearmax/snapshot`, `jq`, `devlink_cell_size_get`, and explicit tc filters to ensure only one crafted packet exits the host. Snapshot semantics and CPU-port TC mapping are hardware-specific.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sharedbuffer_configuration.py`
- Purpose: Python devlink-SB configurator/verifier that randomizes and restores shared-buffer pool, tc-bind, and port-pool settings while ensuring only the targeted object changes.
- Key symbols/config: `RandomValuePicker`, `RecordValuePicker`, `Pool`/`TcBind`/`PortPool` plus list wrappers; `get_pools`, `get_tcbinds`, `get_portpools`, and `check_*` routines drive JSON `devlink sb ... -j` queries and `devlink sb ... set` commands.
- Dependencies / study notes / risks: uses `subprocess`, `json`, `random`; looks for an `mlxsw_spectrum` device via `devlink -j dev info`. Important constraints are encoded in code: pools `4/8/9/10` cannot change `thtype`, multicast TCs (`tc >= 8`) are skipped, and randomness is fixed with `seed(0)` for reproducibility.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/mirror_gre_scale.sh`
- Purpose: Spectrum-2 wrapper for generic GRE mirror scale testing, choosing the resource target from `span_agents`.
- Key symbols/config: `mirror_gre_get_target()` returns `devlink_resource_size_get span_agents` or `+1` for overflow mode.
- Dependencies / study notes / risks: sources `../mirror_gre_scale.sh`; this file only parameterizes resource sizing, leaving topology and test logic to the shared helper.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/port_range_scale.sh`
- Purpose: Spectrum-2 wrapper that maps a generic port-range scale test onto the `port_range_registers` resource.
- Key symbols/config: `port_range_get_target()` returns exact resource size or size+1 for failure tests.
- Dependencies / study notes / risks: sources `../port_range_scale.sh`; standalone value is mainly documenting which devlink resource bounds this feature on Spectrum-2.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/port_scale.sh`
- Purpose: Spectrum-2 wrapper for physical-port scale testing.
- Key symbols/config: `port_get_target()` uses `devlink_resource_size_get physical_ports`.
- Dependencies / study notes / risks: sources `../port_scale.sh`; no additional behavior beyond target derivation.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/resource_scale.sh`
- Purpose: top-level Spectrum-2 scale-test orchestrator that iterates multiple resource families, runs success and overflow modes, and reloads the device between runs.
- Key symbols/config: `ALL_TESTS` list, dynamic `source ${current_test}_scale.sh`, per-test `*_setup_prepare`, `*_test`, optional `*_traffic_test`, and `*_cleanup`; `mlxsw_only_on_spectrum 2+` gates execution.
- Dependencies / study notes / risks: sources `lib.sh`, `tc_common.sh`, `devlink_lib.sh`, `../mlxsw_lib.sh`; cleanup always `devlink_reload`s to avoid router aborts. This file is orchestration glue and assumes each sourced scale helper follows the shared naming contract.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/rif_counter_scale.sh`
- Purpose: Spectrum-2 target calculator for RIF counter scale tests, balancing available RIFs against available RIF counters.
- Key symbols/config: `rif_counter_get_target()` reads `rifs` and `counters rif`, subtracts current RIF occupancy, divides counters by 20 to account for ingress+egress counter KVD cost, then picks `min(max_rifs, max_cnts)`.
- Dependencies / study notes / risks: sources `../rif_counter_scale.sh`; overflow mode is suppressed (`0`) when counters exceed available hostable RIFs, to avoid meaningless “failure” coverage.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/rif_mac_profile_scale.sh`
- Purpose: Spectrum-2 wrapper for `rif_mac_profiles` scale tests.
- Key symbols/config: `rif_mac_profile_get_target()` uses `devlink_resource_size_get rif_mac_profiles` with `+1` overflow.
- Dependencies / study notes / risks: sources `../rif_mac_profile_scale.sh`; pure target-selection shim.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/router_scale.sh`
- Purpose: Spectrum-2 router-scale target calculator using total `kvd` resource rather than a Spectrum-1-specific partition.
- Key symbols/config: `router_get_target()` returns `85%` of `devlink_resource_size_get kvd` for success mode and `+1` for overflow.
- Dependencies / study notes / risks: sources `../router_scale.sh`; the `85%` safety factor is the visible policy choice to avoid exhausting the resource too aggressively during nominal runs.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_flower.sh`
- Purpose: extensive Spectrum-2 ACL/TCAM behavioral suite covering A-TCAM, C-TCAM spill, eRP/delta handling, Bloom filter correctness, rehash/migration tracepoints, and upper bounds like max eRP entries or ACL group size.
- Key symbols/config: `tcflags` starts as `skip_hw` then reruns with `skip_sw` if offload is available; major tests include `single_mask_test`, `identical_filters_test`, `multiple_masks_test`, `ctcam_edge_cases_test`, `delta_*`, `bloom_*`, `max_erp_entries_test`, `collision_test`; tracepoint helpers use `perf record` and `perf script`.
- Dependencies / study notes / risks: sources `lib.sh`, `tc_common.sh`, `devlink_lib.sh`; depends on `perf`, devlink runtime param `acl_region_rehash_interval`, and many `tc filter` insert/delete sequences. This is one of the most stateful files in the set, and several tests explicitly only make sense in `skip_sw` offload mode.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_flower_scale.sh`
- Purpose: Spectrum-2 target calculator for flower-rule scale tests based on available flow counters.
- Key symbols/config: `tc_flower_get_target()` reads `counters flow`, subtracts current occupancy, divides by 2 because each rule consumes packet and byte counters, and returns `+1` for overflow.
- Dependencies / study notes / risks: sources `../tc_flower_scale.sh`; documents the coupling between flower scale and flow-counter resource availability on this generation.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_police_scale.sh`
- Purpose: Spectrum-2 target calculator for policer scale tests.
- Key symbols/config: `tc_police_get_target()` uses `global_policers single_rate_policers`.
- Dependencies / study notes / risks: sources `../tc_police_scale.sh`; trivial wrapper, but clarifies the devlink resource name that bounds offloaded `police` actions.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/vxlan_flooding_ipv6.sh`
- Purpose: tests IPv6 VxLAN flood-list handling on Spectrum-2, where each flood record stores up to four remote VTEPs; verifies flooding remains correct after deleting whole records and then individual remotes.
- Key symbols/config: builds `br0` + `vxlan0`, routes `2001:db8:2::/64` through `$rp2`, appends 16 all-zero FDB entries to `vxlan0 self dst ...`, and counts encapsulated packets via ingress `tc flower` filters on `$rp2`.
- Dependencies / study notes / risks: sources `tc_common.sh` and `lib.sh`; uses `MZ` and bridge FDB programming. Packet expectation arrays are the core study artifact because they encode the intended flood-list compaction semantics after record deletion.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/devlink_lib_spectrum.sh`
- Purpose: Spectrum-specific devlink resource helper library, mainly for reading/saving/restoring KVD partition defaults and applying named KVD profiles.
- Key symbols/config: `KVD_DEFAULTS` associative array, `KVD_CHILDREN`, `KVDL_CHILDREN`, `KVD_PROFILES`; functions `devlink_sp_resource_minimize`, `devlink_sp_size_kvd_to_default`, `devlink_sp_read_kvd_defaults`, `devlink_sp_resource_kvd_profile_set`.
- Dependencies / study notes / risks: sources generic `devlink_lib.sh` and `../mlxsw_lib.sh`; gated to Spectrum-1+ by `mlxsw_only_on_spectrum 1`. Profile setters perform `devlink_reload`, so callers must be tolerant of disruptive device resets.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/devlink_resources.sh`
- Purpose: exercises KVD devlink resource management on Spectrum: named profile application, minimizing individual partitions, and maximizing them near their computed limits.
- Key symbols/config: `profiles_test`, `resources_min_test`, `resources_max_test`; uses `devlink_resource_get ... size_min`, `devlink_resource_size_set`, and reload/restore cycles, with an explicit skip for exact-max `hash_single`/`hash_double`.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib_spectrum.sh`; cleanup restores saved defaults. The “almost maximize” step and explicit skip comment show known edge instability around exact hash partition maxima.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/mirror_gre_scale.sh`
- Purpose: Spectrum wrapper for GRE mirror scale.
- Key symbols/config: `mirror_gre_get_target()` maps to `span_agents`.
- Dependencies / study notes / risks: sources `../mirror_gre_scale.sh`; identical structure to the Spectrum-2 wrapper.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/port_range_scale.sh`
- Purpose: Spectrum wrapper for port-range scale testing.
- Key symbols/config: `port_range_get_target()` maps to `port_range_registers`.
- Dependencies / study notes / risks: sources `../port_range_scale.sh`; pure resource-target shim.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/port_scale.sh`
- Purpose: Spectrum wrapper for physical-port scale testing.
- Key symbols/config: `port_get_target()` uses `physical_ports`.
- Dependencies / study notes / risks: sources `../port_scale.sh`; no additional logic.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/q_in_vni_veto.sh`
- Purpose: Spectrum-specific negative test that a VxLAN port cannot be configured under an 802.1ad bridge with VLAN membership.
- Key symbols/config: `create_vxlan_on_top_of_8021ad_bridge()` builds `br0` with `vlan_protocol 802.1ad`, adds `vx100`, enslaves both, then asserts `bridge vlan add vid 100 dev vx100 pvid untagged` fails and emits an extack mentioning `mlxsw_spectrum`.
- Dependencies / study notes / risks: sources `lib.sh`; simple up/down setup on two ports only. The grep on stderr is the key user-facing validation, not just failure status.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/resource_scale.sh`
- Purpose: Spectrum-1 resource-scale orchestrator that repeats multiple scale helpers under each KVD profile, including optional traffic checks after successful allocation.
- Key symbols/config: loops `for profile in $KVD_PROFILES` and `for should_fail in 0 1`; dynamically sources `${current_test}_scale.sh` and invokes shared naming hooks just like the Spectrum-2 orchestrator.
- Dependencies / study notes / risks: sources `lib.sh`, `tc_common.sh`, and `devlink_lib_spectrum.sh`; cleanup restores KVD defaults instead of unconditional reload. This file shows that Spectrum-1 scale results are profile-dependent, unlike the Spectrum-2 runner.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/rif_counter_scale.sh`
- Purpose: Spectrum-1 target calculator for RIF counter scale; same policy as the Spectrum-2 variant.
- Key symbols/config: `rif_counter_get_target()` balances free `rifs` against `counters rif / 20` and skips overflow when counters exceed possible host RIFs.
- Dependencies / study notes / risks: sources `../rif_counter_scale.sh`; identical visible arithmetic means any generation difference is elsewhere, not in this wrapper.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/rif_mac_profile_scale.sh`
- Purpose: Spectrum-1 wrapper for RIF MAC profile scale.
- Key symbols/config: `rif_mac_profile_get_target()` uses `rif_mac_profiles`.
- Dependencies / study notes / risks: sources `../rif_mac_profile_scale.sh`; minimal adapter only.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/router_scale.sh`
- Purpose: Spectrum-1 router-scale target calculator based on the `kvd hash_single` partition rather than total KVD.
- Key symbols/config: `router_get_target()` returns `85%` of `devlink_resource_size_get kvd hash_single`, or `+1` for overflow.
- Dependencies / study notes / risks: sources `../router_scale.sh`; this file is one visible example of generation-specific resource accounting differences.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/tc_flower_scale.sh`
- Purpose: Spectrum-1 fixed-target wrapper for flower-rule scale tests.
- Key symbols/config: `tc_flower_get_target()` hardcodes `5631`, with comments deriving it from `6144` theoretical max minus one `18-byte MC router rule` bank (`512`) and one ACL catch-all.
- Dependencies / study notes / risks: sources `../tc_flower_scale.sh`; unlike Spectrum-2, this does not consult live counters/resources, so it encodes architecture knowledge directly in comments.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/tc_police_scale.sh`
- Purpose: Spectrum-1 wrapper for policer scale.
- Key symbols/config: `tc_police_get_target()` uses `global_policers single_rate_policers`.
- Dependencies / study notes / risks: sources `../tc_police_scale.sh`; same structure as Spectrum-2.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/vxlan_flooding_ipv6.sh`
- Purpose: Spectrum-1 IPv6 VxLAN flooding test where each flood record stores up to five remote VTEPs; verifies correct flood behavior through record deletions and single-entry removal.
- Key symbols/config: topology mirrors the Spectrum-2 version, but `num_remotes=20` and expectation arrays reflect `5` remotes per record; packet counting again uses ingress flower filters on `$rp2`.
- Dependencies / study notes / risks: sources `tc_common.sh` and `lib.sh`; unlike the Spectrum-2 variant, it does not install extra bridge/host drop filters around flooding setup. The generation-specific study point is the change from 4 to 5 remotes per record.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_action_hw_stats.sh`
- Purpose: verifies mlxsw behavior for tc action hardware statistics modes: default, `immediate`, rejected `delayed`, and `disabled`.
- Key symbols/config: `hw_stats_test()` compares `devlink_resource_get "counters" "flow"` occupancy before/after adding a flower drop rule and checks packet counts; top-level tests vary `action ... hw_stats ...` arguments and expected counter occupancy.
- Dependencies / study notes / risks: sources `tc_common.sh`, `lib.sh`, `devlink_lib.sh`; requires `check_tc_action_hw_stats_support`. The key integration point is that `disabled` should consume no flow-counter resources and report zero matched packets in software stats.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_flower_scale.sh`
- Purpose: generic offloaded flower-rule scale helper that inserts many IPv6-destination flower drops, checks `in_hw` status, and optionally sends traffic to sampled rules.
- Key symbols/config: `tc_flower_rules_create` writes a `tc -b` batch with handles `42$i`; `__tc_flower_test` counts offloaded flower rules from `tc -j -s`; `tc_flower_traffic_test` targets powers-of-two rule indices and checks per-handle packets.
- Dependencies / study notes / risks: standalone helper sourced by generation-specific wrappers; depends on `tc_offload_check`, `jq`, `MZ`, and VRF helpers. The count limit is capped at `65536` because it uses lower 16-bit IPv6 suffixes and tc priority space.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_police_occ.sh`
- Purpose: validates devlink policer occupancy accounting, including shared policers referenced by multiple filters.
- Key symbols/config: `tc_police_occ_get()` reads `global_policers single_rate_policers`; `tc_police_occ_test()` adds/removes standalone police actions and then two rules sharing `index 10`, checking occupancy deltas after each step.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib.sh`; this is purely a resource-accounting test and does not send traffic. Shared-index behavior is the main regression surface.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_police_scale.sh`
- Purpose: generic helper for policer scale tests by attaching one police action per IPv6-destination flower rule on ingress.
- Key symbols/config: `tc_police_rules_create` writes a `tc -b` batch with `action police rate 10mbit burst 100k conform-exceed drop/ok`; `__tc_police_test` counts `options.in_hw == true`; `tc_police_setup_prepare` and cleanup provide the one-host/one-switch topology.
- Dependencies / study notes / risks: expects generation-specific wrappers to supply target counts; depends on `tc_offload_check`, `jq`, and shared VRF helpers. Unlike `tc_flower_scale.sh`, there is no traffic validation helper here.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_restrictions.sh`
- Purpose: negative/positive restriction matrix for mlxsw tc offload rules around shared blocks, redirect, multi-mirror, matchall placement, sample, and police action limits.
- Key symbols/config: notable tests are `shared_block_drop_test`, `egress_redirect_test`, `multi_mirror_test`, `matchall_*`, `police_limits_test`, and `multi_police_test`; `mlxsw_only_on_spectrum 1` gates one sample restriction.
- Dependencies / study notes / risks: sources `tc_common.sh`, `lib.sh`, `devlink_lib.sh`, `mlxsw_lib.sh`; requires `check_tc_shblock_support`. This file is valuable for driver policy constraints rather than datapath correctness.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_sample.sh`
- Purpose: comprehensive tc-sample validation suite covering global matchall sampling, ACL-based sampling, rate bounds, conflict rules, and metadata fields such as ingress/egress ifindex, out-tc, congestion occupancy, and latency.
- Key symbols/config: `psample_capture_start`/`stop` run external `psample` into `CAPTURE_FILE`; tests include `tc_sample_rate_test`, `tc_sample_conflict_test`, `tc_sample_md_*`, `tc_sample_acl_*`; LAG variants use `bond` devices on both host and router sides.
- Dependencies / study notes / risks: sources `lib.sh`, `devlink_lib.sh`, `mlxsw_lib.sh`, and requires `psample` from libpsample. Several metadata tests are Spectrum-2+ only; rate assertions allow ±25%, and occupancy/latency checks depend on sampled text output format and prolonged traffic generation.
