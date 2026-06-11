## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge.sh`
Purpose: selftest for L3 routing through a VLAN-aware bridge where the routed interface is the bridge device itself and one bridge port is repeatedly remastered / reconfigured.

Important symbols/configuration: `ALL_TESTS` exercises baseline IPv4/IPv6 reachability, `config_remaster`, removal/addition of bridge self PVID, and `config_late_pvid`; `router_create()` builds `br1` with `vlan_filtering 1`, assigns L3 addresses to `br1` and `$swp2`, and enslaves `$swp1`. `config_remove_pvid()` and `config_add_pvid()` mutate bridge self VLAN 1 state, while `config_late_pvid()` tests `vlan_default_pvid` timing relative to enslaving.

Dependencies: heavy use of `lib.sh` helpers such as `simple_if_init`, `__addr_add_del`, `vrf_prepare`, `forwarding_enable`, `ping_test`, `tests_run`; shell `ip` and `bridge` CLIs are the kernel control plane.

Integration role: validates that the bridge device can act as routed ingress while VLAN/PVID handling and bridge-port master changes do not break forwarding unexpectedly.

Risks/study notes: behavior depends on bridge self VLAN semantics and default PVID rules; the hardcoded `sleep 2` waits imply asynchronous kernel state propagation; failures around `config_remove_pvid` are intended and help isolate whether routing depends on the bridge self PVID.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_1d.sh`
Purpose: tests classic 802.1d bridges used as routed SVIs via separate VLAN upper devices on one physical port.

Important symbols/configuration: `h1_create()` creates host VLAN uppers `100` and `200`; `router_create()` creates `$swp1.100`/`$swp1.200`, then bridges `br1`/`br2` with `vlan_filtering 0`, each carrying a distinct routed subnet. `config_remaster()` temporarily detaches both VLAN uppers from their bridges and reattaches them.

Dependencies: `lib.sh` VLAN and VRF helpers plus `ip` commands. The topology relies on VLAN upper netdevices rather than bridge VLAN filtering.

Integration role: covers the “bridge-per-VLAN” model and confirms remastering VLAN uppers does not disturb dual-subnet routing.

Risks/study notes: teardown order matters because addresses live on bridge devices while traffic enters via VLAN uppers; duplicate pattern with IPv4/IPv6 routes makes this a good reference for 1d-vs-1q behavioral differences.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_1d_lag.sh`
Purpose: extends the 802.1d bridge test to LACP teams on both host and switch sides, with VLAN uppers on top of LAG devices.

Important symbols/configuration: `REQUIRE_TEAMD="yes"` gates the test on teamd availability; `lag1`/`lag4` are host-side teams, `lag2`/`lag3` are switch-side teams; `br1` and `br2` enslave `lag2.100` and `lag2.200`. `ALL_TESTS` stresses both team-member deslave/enslave operations and remastering of `lag2` VLAN uppers.

Dependencies: `team_create`/`team_destroy`, VLAN helpers, VRF helpers from `lib.sh`; control plane is `ip link`, `ip route`, and teamd-backed LAG operation.

Integration role: validates stacked constructs: physical ports -> team -> VLAN upper -> bridge -> routed interface, plus mirrored topology on the far side.

Risks/study notes: many operations briefly bring members down/up, so race sensitivity is higher than in non-LAG tests; `config_wait()` explicitly waits on `lag2`/`lag3`, signaling convergence is part of the contract.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_lag.sh`
Purpose: tests routing through a VLAN-aware bridge containing a team device, plus a routed team on the opposite side.

Important symbols/configuration: `lag2` is enslaved directly to bridge `br1` with `vlan_filtering 1`; `lag3` is a plain routed team. `ALL_TESTS` covers member churn on both teams, remastering `lag2`, and moving `lag3` into and back out of the bridge via `config_remaster_lag3()`.

Dependencies: `lib.sh`, teamd, `ip link`, and bridge support. `EXTRA_SOURCE` hook allows extra shell to be sourced after `lib.sh`.

Integration role: exercises interaction between bridge mastership and team mastership at the device level rather than VLAN-upper level.

Risks/study notes: moving `lag3` into `br1` is intentionally unusual and checks cleanup/state restoration logic; default `ALL_TESTS` is shell-parameterized, so callers can override test matrix.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_pvid_vlan_upper.sh`
Purpose: validates that creating and deleting a VLAN upper on the same VLAN as the bridge PVID does not disturb L3 forwarding.

Important symbols/configuration: `br1` is created with `vlan_filtering 1 vlan_default_pvid 0`, then self VLAN 10 is added as `pvid untagged`; `shuffle_pvid()` creates `br1.10` with an arbitrary IPv4 address and destroys it again.

Dependencies: `lib.sh` for VRF/VLAN/address helpers, `bridge vlan` CLI, and VLAN upper creation.

Integration role: narrow regression test for bridge-internal PVID handling when a same-VLAN upper device appears/disappears.

Risks/study notes: the comment explicitly states the upper is created only to force an L3 netdevice; failures likely indicate bridge VLAN bookkeeping leaks between self-VLAN state and upper-device state.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan.sh`
Purpose: tests routing through a VLAN-aware bridge with multiple self VLANs and runtime switching of which VLAN is the routed PVID.

Important symbols/configuration: host `h1` has VLANs `555` and `777`; `br1` initially has self VLAN `555 pvid untagged` plus self/non-self membership for `777`. `config_777()` moves PVID from 555 to 777, and `config_555()` restores it; `vlan()` sanity-checks add/remove of a non-PVID self VLAN 333.

Dependencies: `lib.sh`, `bridge vlan`, and common ping helpers.

Integration role: regression coverage for the bridge self VLAN state machine, especially whether L3 adjacency follows the currently active PVID.

Risks/study notes: the expected failures after `config_777()` are deliberate and confirm traffic pinned to `h1.555` no longer works while `h1.777` does; test is sensitive to bridge self VLAN semantics, not port VLAN filtering alone.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan_upper.sh`
Purpose: tests routing where the router endpoints are bridge VLAN upper devices (`br1.555`, `br1.777`) rather than addresses on the bridge base device.

Important symbols/configuration: `router_create()` creates `br1` with VLAN filtering, installs self VLANs 555/777, adds per-port VLAN membership, then creates VLAN uppers `br1.555` and `br1.777` with addresses. `respin_config()` temporarily removes both ports from the bridge, re-adds them, and reapplies VLAN membership.

Dependencies: `lib.sh`, VLAN upper helpers, `bridge vlan`, standard `ip link`.

Integration role: covers the “router on bridge VLAN netdevice” model, distinct from bridge self-address tests elsewhere in this group.

Risks/study notes: `respin_config()` does not explicitly delete/recreate VLAN uppers, so the test is about lower-device remastering preserving upper-device forwarding; ordering of VLAN re-add after remaster is essential.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan_upper_pvid.sh`
Purpose: checks PVID transitions when L3 lives on a bridge VLAN upper (`br1.10`) rather than on the bridge device.

Important symbols/configuration: `br1` starts with self VLAN 10 and upper `br1.10`; `pvid_set_unset()` toggles PVID on VLAN 10, `pvid_set_move()` moves PVID from 10 to 20. Both are followed by forwarding tests expecting no breakage.

Dependencies: `lib.sh`, `bridge vlan`, VLAN upper creation.

Integration role: targeted regression for bridge PVID mutations with an existing routed VLAN upper.

Risks/study notes: `shuffle_vlan()` is a stub and unused; since no VLAN 20 upper or port membership is created, `pvid_set_move()` is checking that changing bridge self PVID does not invalidate the existing routed VLAN upper path.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_broadcast.sh`
Purpose: tests IPv4 directed-broadcast forwarding behavior under `bc_forwarding` sysctls.

Important symbols/configuration: three VRF-scoped hosts connect to a 3-interface router; `bc_forwarding_disable/enable/restore()` manipulate `net.ipv4.conf.{all,$rp1,$rp2}.bc_forwarding`. `ping_test_from()` uses broadcast ping and greps for expected responder IPs.

Dependencies: `lib.sh` for VRF setup, sysctl save/restore, ping helpers. Uses raw `sysctl_set`/`sysctl_restore` behavior from the harness.

Integration role: verifies router behavior for directed broadcast, limited broadcast, and same-subnet broadcast across multiple interfaces.

Risks/study notes: the test intentionally distinguishes “reply from router itself” vs “forwarded reply from remote host”; `icmp_echo_ignore_broadcasts` is temporarily disabled globally, so cleanup correctness matters.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh.sh`
Purpose: tests nexthop-object-based ECMP/weighted multipath routing, blackhole nexthops, and nexthop statistics.

Important symbols/configuration: `routing_nh_obj()` creates IPv4 and IPv6 nexthop objects/groups (`101-106`, `201-206`) and installs routes via `nhid`; `multipath4_test()`/`multipath6_test()` mutate group weights and compare per-link TX counters against expected ratios via `multipath_eval`. `ping_*_blackhole()` verifies both single blackhole nexthops and blackhole groups fail traffic.

Dependencies: `lib.sh`, `router_mpath_nh_lib.sh`, `ip nexthop`, `jq`, `mausezahn`. Early probe `ip nexthop ls` skips the whole script if the platform lacks nexthop object support.

Integration role: baseline coverage for modern nexthop objects, separate from legacy inline multipath routes.

Risks/study notes: hardcoded nexthop IDs require clean teardown; link-local IPv6 nexthops are reused for IPv4 routes mid-test, so address-family handling is a key kernel surface.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh_lib.sh`
Purpose: shared support for nexthop statistics tests across regular and resilient multipath scripts.

Important symbols/configuration: `nh_stats_do_test()` compares packet deltas from physical TX counters (`$rp12`, `$rp13`) with per-member nexthop stats returned by a passed getter; `nh_stats_test_dispatch()` toggles `hw_stats on/off` for a group and branches depending on JSON `enabled` status from `ip -s -j -d nexthop show`. `check_nhgw16()` probes 16-bit weight support by attempting `group "$nhid,65535"`.

Dependencies: assumes globals like `$rp12`, `$rp13`, `$MZ`, helpers `link_stats_tx_packets_get`, `nh_stats_get`, `nh_stats_get_hw`, `xfail_on_veth`, `absval`, `check_err` from `lib.sh`.

Integration role: encapsulates all software-vs-hardware nexthop stat validation, keeping per-topology scripts focused on route setup.

Risks/study notes: tolerance is hardcoded to `< 10` packets; missing `hw_stats` support is treated as skip rather than failure, which matters when interpreting CI signal quality.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh_res.sh`
Purpose: resilient nexthop-group variant of the multipath nexthop tests.

Important symbols/configuration: `routing_nh_obj()` creates `type resilient buckets 512 idle_timer 0` groups; `multipath_test()` systematically varies `idle_timer` (`0`, `120`, `5`) and checks whether weight changes take effect immediately, are deferred, or take effect after idle time. IPv6 path uses `multipath6_l4_test()` explicitly with L4 hashing.

Dependencies: same base dependencies as `router_mpath_nh.sh` plus `router_mpath_nh_lib.sh`.

Integration role: validates resilient hashing semantics rather than plain weighted group semantics.

Risks/study notes: sleeps are semantically important here, not just stabilization delays; expected ratios deliberately change under `idle_timer 120`, so misreading them as ordinary weighted ECMP would be wrong.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_seed.sh`
Purpose: tests the global IPv4 multipath hash seed interface and its effect on nexthop-group member selection.

Important symbols/configuration: `nexthops_create()` builds 10-member IPv4 and IPv6 nexthop groups with `hw_stats on`; `probe_nh()` snapshots per-member packet counters via JSON/jq and infers the active nexthop index; `test_mpath_seed()` sweeps 100 seeds and ensures all 10 members get hit; `test_mpath_seed_stability()` verifies repeated use of the same seed yields the same selected member.

Dependencies: `lib.sh`, `ip nexthop`, `jq`, `mausezahn`, sysctl access to `net.ipv4.fib_multipath_hash_seed`.

Integration role: covers the user-facing control surface for multipath hash seeding and verifies both set/get behavior and deterministic selection.

Risks/study notes: IPv6 traffic is still controlled through the IPv4 hash-seed sysctl, matching current kernel interface naming; active-member detection uses a threshold of `> 8` packets, so traffic volume assumptions are built in.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_multicast.sh`
Purpose: comprehensive multicast routing selftest for IPv4/IPv6, including installed `(S,G)` routes, RPF failures, and unresolved-route queueing.

Important symbols/configuration: `adf_mcd_start` is required before setup; `create_mcast_sg()` and `delete_mcast_sg()` wrap `mc_cli add/remove`. `mcast_v4/v6()` validate installed route forwarding, `rpf_v4/v6()` validate reverse-path filtering plus trap-to-CPU observation using `skip_hw`, and `unres_v4/v6()` validate kernel unresolved queue behavior that user space resolves via `(*,G)` rules.

Dependencies: `lib.sh`, `tc_common.sh`, `mc_cli`/multicast daemon support via `adf_mcd_start`, `tc flower`, `mausezahn`.

Integration role: bridges multicast routing control-plane behavior with dataplane observation using tc counters.

Risks/study notes: this script depends on asynchronous user-space reaction for unresolved queue tests, so environmental timing matters; the `skip_hw` RPF trap filter is intentionally a no-op on pure software paths.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_multipath.sh`
Purpose: legacy multipath-route test using inline `ip route ... nexthop ...` syntax instead of nexthop objects.

Important symbols/configuration: `router1_create()` and `router2_create()` install direct multipath routes with two nexthops; `multipath4_test()`/`multipath6_test()` replace route weights in place, send many UDP flows, then compare egress packet deltas on the two transit links.

Dependencies: `lib.sh`, `mausezahn`, sysctl multipath hash policy, and helper `multipath_eval`.

Integration role: baseline coverage for classic ECMP/weighted multipath behavior without nexthop object infrastructure.

Risks/study notes: unlike the nexthop-object tests, route mutation is route-wide and not reference-counted by ID; useful for comparing old control plane vs `ip nexthop` behavior.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_nh.sh`
Purpose: simplest nexthop-object smoke test verifying ordinary routing through AF_INET6 nexthop objects shared by IPv4 and IPv6 routes.

Important symbols/configuration: `routing_nh_obj()` creates nexthops `101` and `102` with `ip -6 nexthop add id ... dev ...`, then installs IPv4 and IPv6 routes via `nhid`. The comment explicitly notes AF_INET6 objects are used so both families can share them.

Dependencies: `lib.sh`, `tc_common.sh` (though tc is only used for clsact setup on `$rp2`), `ip nexthop`.

Integration role: minimal correctness check for plain non-group nexthop objects and family-independent route binding.

Risks/study notes: routes are installed in the default table, not per-VRF router tables, so setup relies on overall namespace/VRF arrangement from the harness; no explicit `ip nexthop del` cleanup is present.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_vid_1.sh`
Purpose: verifies VLAN ID 1 works as an ordinary routed VLAN on both hosts and router ports.

Important symbols/configuration: each host gets a VLAN upper `.1` inside a VRF; router creates physical `$rp1/$rp2` plus VLAN uppers `$rp1.1/$rp2.1` and assigns IPv4/IPv6 addresses there.

Dependencies: `lib.sh` VLAN and VRF helpers, `ip link add link ... type vlan id 1`.

Integration role: specific regression for special-case handling of VID 1, which is often treated differently by bridge/switch defaults.

Risks/study notes: because VLAN 1 is commonly default/native, this test is valuable for spotting accidental filtering or implicit membership bugs.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets.sh`
Purpose: slow-path driver for ETS qdisc tests.

Important symbols/configuration: sources `sch_ets_core.sh`, sets `ALL_TESTS`, and implements `switch_create()` plus the required `collect_stats()` callback. `switch_create()` places a `tbf` bottleneck on `$swp2` and sets `PARENT="parent 1:"` so ETS is nested beneath it.

Dependencies: `sch_ets_core.sh`, `qdisc_parent_stats_get`, `defer`, and tc qdisc support.

Integration role: concretizes the generic ETS template for software-path testing by enforcing egress congestion.

Risks/study notes: DWRR behavior only manifests if the bottleneck is active; without overcommitment, many assertions in the shared test layer would be meaningless.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets_core.sh`
Purpose: reusable topology/setup layer for ETS qdisc tests.

Important symbols/configuration: defines 3 VLAN-based streams with 802.1p mappings; exposes callbacks `ets_start_traffic()` and `ets_change_qdisc()`. `ets_change_qdisc_priomap()` configures ETS with a `priomap`, while `ets_change_qdisc_classifier()` instead installs basic filters mapping `meta(priority)` to bands.

Dependencies: `lib.sh`, `sch_ets_tests.sh`, traffic helpers like `start_traffic`, `defer`, VRF setup helpers.

Integration role: separates hardware/software-specific driver logic from common ETS topology and qdisc-programming logic.

Risks/study notes: `QDISC_DEV` state tracks whether `tc qdisc add` or `change` should be used; classifier mode only installs filters on initial add, so callers depend on persistent filter layout across later `change` operations.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets_tests.sh`
Purpose: common ETS behavioral assertions for strict priority and DWRR.

Important symbols/configuration: `WS` encodes band mode/quantum (`0` means strict); `__ets_dwrr_test()` starts selected streams, samples per-stream byte counters, then uses `strict_eval`, `notraf_eval`, or `multipath_eval` based on `WS`. `ets_qdisc_setup()` synthesizes `WS` and drives `ets_change_qdisc`.

Dependencies: expects global callbacks/variables from the driver and core layer: `$put`, `collect_stats`, `ets_start_traffic`, `ets_change_qdisc`, traffic helpers.

Integration role: central test oracle for all ETS drivers.

Risks/study notes: evaluation is statistical and time-based, so noisy environments can cause false negatives; `ets_test_plug()` is a structural test for qdisc replacement/class hierarchy rather than throughput fairness.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_red.sh`
Purpose: tests RED and ECN behaviors, including early drop, ECN marking, `nodrop`, and qevent mirroring hooks.

Important symbols/configuration: topology uses one always-on TBF stream from `h1` to saturate `$swp3`, then extra traffic from `h2` builds backlog into RED under a root TBF. `install_qdisc()` installs RED with `min $BACKLOG max $((BACKLOG + 1)) probability 1`; helper routines measure backlog, marked packets, mirrored packets, and sustained rates.

Dependencies: `lib.sh`, tc qdisc/filter stats helpers, `mausezahn`, clsact/qevent support.

Integration role: stress-tests RED control behavior under a deterministic congestion setup.

Risks/study notes: many assertions rely on building queue depth near a target; because qdisc limits are internally rounded, the script explicitly accounts for approximation; mirrored qevent checks use a dummy `_drop_test` device.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_core.sh`
Purpose: common topology and rate-measurement code for TBF shaping tests, including per-class shaping under parent qdiscs.

Important symbols/configuration: creates two VLAN streams (`10`, `11`) with priority mapping; `do_tbf_test()` measures ingress bytes on `$h2` over 10 seconds and compares observed rate to expected Mbit/s within 5%. `switch_create()` builds VLAN-aware bridges between `$swp1` and `$swp2`.

Dependencies: `lib.sh`, tc filter/qdisc helpers, traffic helpers, `TCFLAGS` from environment/harness.

Integration role: shared substrate for root TBF, TBF-under-ETS, and TBF-under-PRIO tests.

Risks/study notes: the rate check assumes TBF uses decimal megabits; byte counters are inferred through tc ingress filters on `$h2`, so classifier correctness is part of the measurement path.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_ets.sh`
Purpose: thin wrapper selecting ETS as the parent qdisc arrangement for shared TBF tests.

Important symbols/configuration: sets `QDISC="ets strict"` and sources `sch_tbf_etsprio.sh`.

Dependencies: entirely depends on the shared implementation in `sch_tbf_etsprio.sh` and `sch_tbf_core.sh`.

Integration role: parameterized entrypoint to reuse one test body for ETS vs PRIO.

Risks/study notes: behavior differences are inherited from the string expansion in the shared file; this script itself has no cleanup/setup logic.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_etsprio.sh`
Purpose: shared implementation for “TBF as child of ETS/PRIO” and “ETS/PRIO as child of root TBF”.

Important symbols/configuration: `QDISC_TYPE=${QDISC% *}` derives a display label; `tbf_test()` installs `$QDISC` at root with child TBFs on bands `10:3` and `10:2`; `tbf_root_test()` reverses the hierarchy with root TBF and child `$QDISC`.

Dependencies: `sch_tbf_core.sh`, tc qdisc/class operations.

Integration role: removes duplication between ETS and PRIO variants while preserving separate topologies of parent/child qdisc placement.

Risks/study notes: PRIO requires at least 3 bands even though only two are used, which is why the map is always 3-band; `sch_tbf_pre_hook` is an optional extension point before running tests.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_prio.sh`
Purpose: thin wrapper selecting PRIO as the parent qdisc arrangement for shared TBF tests.

Important symbols/configuration: sets `QDISC="prio bands"` and sources `sch_tbf_etsprio.sh`.

Dependencies: same shared TBF infrastructure as the ETS wrapper.

Integration role: alternate entrypoint for PRIO-backed class shaping coverage.

Risks/study notes: because the implementation is shared, any ETS/PRIO divergence is encoded indirectly through the `QDISC` string passed to tc.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_root.sh`
Purpose: tests a simple root TBF without PRIO/ETS layering.

Important symbols/configuration: `tbf_test_one()` installs a root `tbf` on `$swp2` with handle `108:` and validates stream 10 at `400Mbit`; `ALL_TESTS` only includes baseline ping plus the TBF test.

Dependencies: `sch_tbf_core.sh` and its topology/measurement helpers.

Integration role: simplest shaping baseline against which the layered variants can be compared.

Risks/study notes: only one VLAN stream is measured, so it does not cover class differentiation; still useful for isolating plain TBF datapath issues from hierarchy issues.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/skbedit_priority.sh`
Purpose: verifies `action skbedit priority` influences band selection on a downstream PRIO qdisc.

Important symbols/configuration: bridge between `$swp1` and `$swp2`; `$swp2` root qdisc is `prio bands 8 priomap 7 6 5 4 3 2 1 0`. `test_skbedit_priority_one()` installs a flower rule either on `$swp1 ingress` or `$swp2 egress`, sends 10 UDP packets, then checks the expected PRIO class counter `10:$((8 - prio))`.

Dependencies: `lib.sh`, tc qdisc/filter stats helpers, `mausezahn`.

Integration role: covers metadata rewrite on both ingress and egress paths and its effect on later qdisc classification.

Risks/study notes: mapping is intentionally inverted by the `priomap`; verifying both filter hit count and class packet count prevents false passes from unrelated traffic.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_actions.sh`
Purpose: broad action regression suite for tc: drop/ok, mirred redirect/mirror, trap, egress-to-ingress redirect, VLAN push, and offload-vs-software parity.

Important symbols/configuration: `tcflags` toggles between `skip_hw` and `skip_sw`; `mirred_egress_test()` parameterizes redirect vs mirror and flower vs matchall classifiers. Notable advanced cases are `mirred_egress_to_ingress_test()`/`_tcp_test()` which combine `ct`, NAT rewrites, `skbedit ptype host`, and mirred back to the same device ingress.

Dependencies: `tc_common.sh`, `lib.sh`, `ncat`, `mausezahn`, conntrack/tc action support.

Integration role: validates multiple tc action pipelines in a small L2/L3 lab and then reruns under offload if available.

Risks/study notes: switch port MACs are temporarily swapped to make redirection paths deterministic; the TCP egress-to-ingress test creates temp files and depends on local socket connectivity within the VRF.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_chains.sh`
Purpose: tests tc chain creation, reachability via `goto chain`, and chain templates.

Important symbols/configuration: `unreachable_chain_test()` confirms a filter in chain 1 is inert until linked; `gact_goto_chain_test()` makes the default-chain rule jump to chain 1. `create_destroy_chain()` and `template_filter_fits()` exercise JSON chain introspection and per-chain flower templates.

Dependencies: `tc_common.sh`, `lib.sh`, `jq`, and harness helper `check_tc_chain_support`.

Integration role: covers chain control-plane semantics as well as enforcement of chain-local filter templates.

Risks/study notes: template tests intentionally expect some insertions to fail; this is a good file for understanding tc’s “chain as schema boundary” behavior.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_common.sh`
Purpose: tiny helper library for waiting on tc rule hit counters.

Important symbols/configuration: `TC_HIT_TIMEOUT` is configurable; `tc_check_packets`, `tc_check_at_least_x_packets`, and `tc_check_packets_hitting` all wrap `busywait ... tc_rule_handle_stats_get`.

Dependencies: assumes `busywait`, `until_counter_is`, and `tc_rule_handle_stats_get` from `lib.sh`.

Integration role: standardizes asynchronous tc hit checking across many forwarding selftests.

Risks/study notes: all users inherit polling-based timing sensitivity from this file; if counters update slowly in hardware, `TC_HIT_TIMEOUT` tuning matters.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower.sh`
Purpose: large flower classifier match suite covering L2, IPv4, VLAN PCP/VID, TOS/TTL, indev, MPLS fields, MPLS LSE-depth matching, and ERSPAN options.

Important symbols/configuration: each test installs one or more flower rules on `$h2 ingress`, sends crafted packets with `mausezahn`, and verifies only the intended rule hits. Helpers like `mpls_lse()` build raw MPLS label stack entries; `match_erspan_opts_test()` creates ERSPAN tunnels and matches decapsulated metadata via `erspan_opts`.

Dependencies: `tc_common.sh`, `lib.sh`, tc offload support, MPLS/ERSPAN kernel capabilities, tunnel helpers from `lib.sh`.

Integration role: primary match-coverage file for flower parsing across many protocols and encapsulations.

Risks/study notes: some tests intentionally use `action continue` so counters are observable without dropping traffic; MPLS/ERSPAN subtests are capability-gated and should be read as optional surfaces.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_cfm.sh`
Purpose: flower classifier tests for CFM (Connectivity Fault Management) protocol fields.

Important symbols/configuration: `generate_cfm_hdr()` synthesizes the first 4 bytes of a CFM header from MD level, opcode, flags, and TLV offset; tests cover matching on `cfm op`, `cfm mdl`, and their combination.

Dependencies: `tc_common.sh`, `lib.sh`, raw Ethernet frame generation via `mausezahn`.

Integration role: focused parser validation for the `protocol cfm` flower path.

Risks/study notes: all packets are raw EtherType `0x8902`; since only the fixed header prefix is built, this file is specifically about classifier extraction, not protocol correctness beyond those bytes.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_l2_miss.sh`
Purpose: tests the flower `l2_miss` key on bridge egress for unknown/known unicast, registered/unregistered multicast, link-local multicast, and broadcast.

Important symbols/configuration: bridge `br1` with tc attached to `$swp2 egress`; unicast test toggles an FDB entry, multicast tests toggle MDB entries, and link-local multicast/broadcast verify expected `l2_miss` semantics. `test_l2_miss_multicast()` temporarily enables bridge multicast querier behavior and configures `$swp2` as a multicast router port.

Dependencies: `lib.sh`, `tc_common.sh`, `bridge fdb/mdb` commands, `mausezahn`.

Integration role: validates bridge forwarding database state is surfaced correctly to tc matching.

Risks/study notes: multicast registration tests depend on querier timing (`sleep 10`); link-local multicast intentionally remains miss-classified because MDB registration is not involved.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_port_range.sh`
Purpose: validates flower source/destination L4 port range matching for IPv4/IPv6 and UDP/TCP, plus a drop case.

Important symbols/configuration: `__test_port_range()` installs matching rules on `$swp1 ingress` and `$swp2 egress`, sends packets at min/mid/max boundary values and outside-range values, then checks only in-range traffic hits. `test_port_range_ipv4_udp_drop()` specifically exercises range matching with `action drop`.

Dependencies: `lib.sh`, `tc_common.sh`, `mausezahn`.

Integration role: focused parser/compare coverage for `src_port A-B` and `dst_port C-D` syntax.

Risks/study notes: the tests cover both symmetric “both ports ranged” and mixed “source range + fixed destination” cases; useful when debugging range offload mismatches.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_router.sh`
Purpose: tests flower `indev` matching on router egress, where ingress interface information must survive L3 forwarding.

Important symbols/configuration: 3-subnet routed topology; `match_indev_egress_test()` installs two egress rules on `$rp3` keyed by `indev $rp1` vs `indev $rp2`, then sends one packet from each source network to `$h3`.

Dependencies: `tc_common.sh`, `lib.sh`, routing enabled in setup, tc offload check.

Integration role: ensures routed skb metadata exposes original ingress port to egress flower classification.

Risks/study notes: only offload mode is executed (`tests_run` only after `tc_offload_check` success with `tcflags="skip_sw"`), so this file is specifically aimed at hardware datapaths.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_mpls_l2vpn.sh`
Purpose: tests L2VPN-style Ethernet-over-MPLS forwarding built purely from tc actions.

Important symbols/configuration: on ingress of edge ports, traffic gets `mpls mac_push`, then `vlan push_eth` to synthesize an outer Ethernet header, then `mirred` to the MPLS port; MPLS ingress does the inverse with `vlan pop_eth` and `mpls pop protocol teb`. Labels 101 and 102 distinguish the two LER directions.

Dependencies: `lib.sh`, tc action support for MPLS and Ethernet header push/pop.

Integration role: demonstrates tc as a programmable pseudowire datapath without involving IP routing or dedicated tunnel devices.

Risks/study notes: both plain IPv4 and IPv6 pings are used, but the transport is L2 pseudowire; offload rerun is attempted after baseline, so differences here can expose hardware action-pipeline gaps.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_police.sh`
Purpose: exercises tc police action for byte-rate, packet-rate, shared policers, mirroring of conform traffic, and MTU-based policing.

Important symbols/configuration: routed 3-leg topology with `$h2` as primary sink and `$h3` as mirror sink. `police_common_test()` and `police_pps_common_test()` compute effective rate from tc counters after 10 seconds of constant `mausezahn` UDP load; `police_shared_test()` reuses policer `index 10` across ingress and egress rules. `police_mtu_common_test()` verifies `overlimits` and conform forwarding counts for packets above/below `mtu 1042`.

Dependencies: `tc_common.sh`, `lib.sh`, tc police action, `mausezahn`.

Integration role: one of the main policing validation suites, covering both byte and packet accounting plus action chaining.

Risks/study notes: rate tolerances are fairly wide at ±10%; mirroring tests use `drop/pipe` so exceeded traffic is dropped while conform traffic is mirrored, which is easy to misread if only looking at sink counters.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_shblocks.sh`
Purpose: tests shared tc blocks and `indev` matching within a block attached to multiple devices.

Important symbols/configuration: both switch ports attach `ingress_block 22 egress_block 23` via clsact; `shared_block_test()` proves one block rule sees traffic from both ports, while `match_indev_test()` differentiates packets by incoming device within the shared block.

Dependencies: `tc_common.sh`, `lib.sh`, harness helper `check_tc_shblock_support`.

Integration role: validates shared-block semantics and per-port metadata preservation across shared attachment points.

Risks/study notes: both hosts use the same IP and both switch ports the same IP/MAC target model, so the test isolates block behavior rather than L3 forwarding correctness.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_taprio.sh`
Purpose: advanced TSN/TAPRIO selftest combining PTP synchronization, ETF/TXTIME scheduling, gate control lists, max-SDU enforcement, and clock-jump resilience.

Important symbols/configuration: relies on `tsn_lib.sh`; `taprio_replace()` installs a two-entry gate schedule with `flags 0x2`, `base-time 0`, and gate masks derived from `STREAM_PRIO_*`; `run_test()` uses `isochron` to send timestamped frames and checks both packet reception count and median end-to-end delay against expected gate behavior. `probe_path_delay()` empirically measures path delay before taprio tests.

Dependencies: `tc_common.sh`, `lib.sh`, `tsn_lib.sh`, external `python3`, `isochron`, `linuxptp` tools, taprio offload support.

Integration role: end-to-end validation of hardware-assisted time-aware shaping rather than simple parser/action behavior.

Risks/study notes: this script is timing-sensitive and offload-only; clock jumps are deliberate fault injections, and many tunables (`CYCLE_TIME_NS`, `FUDGE_FACTOR`, `SHIFT_TIME_NS`) are chosen conservatively to tolerate kernel overhead.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_tunnel_key.sh`
Purpose: tests the `tunnel_key set ... nofrag` action flag using an external VXLAN device.

Important symbols/configuration: `h1_create()` builds `h1-et` as `vxlan ... external`, attaches clsact, and constrains MTUs so oversized encapsulated packets would fragment unless `nofrag` is set. `tunnel_key_nofrag_test()` installs ingress rules on `$swp1` that distinguish `ip_flags nofrag`, `firstfrag`, and `nofirstfrag`, then toggles the action between `nofrag` set and unset with `tc actions change`.

Dependencies: `tc_common.sh`, `lib.sh`, tunnel helpers, tc tunnel_key support.

Integration role: focused regression for outer-IP fragmentation control on encapsulation actions.

Risks/study notes: the test explicitly capability-checks `tc action ... nofrag`; packet sizes `930` vs `931` are chosen to straddle the effective encapsulation MTU boundary.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_vlan_modify.sh`
Purpose: tests `action vlan modify id` on ingress and egress to bridge traffic between otherwise isolated VLANs.

Important symbols/configuration: hosts use VLAN 85 and 65 respectively; bridge `br0` is configured to allow both VLANs on both ports, but forwarding initially fails because endpoints live on different VLAN IDs. `vlan_modify_ingress()` and `vlan_modify_egress()` install flower rules that rewrite tags on both switch ports and then re-run IPv4/IPv6 pings.

Dependencies: `lib.sh`, tc clsact/filter support, bridge VLAN configuration.

Integration role: validates that tc VLAN ID rewrite can transparently bridge differently-tagged endpoints.

Risks/study notes: the bridge already permits both VLANs, so the tc rewrite is the only missing piece; this isolates tag mutation semantics from bridge membership issues.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tsn_lib.sh`
Purpose: helper library for TSN/PTP-based tests, especially `tc_taprio.sh`.

Important symbols/configuration: capability gates via `REQUIRE_ISOCHRON` and `REQUIRE_LINUXPTP`; process helpers manage `phc2sys` and `ptp4l` with dynamic global variable names per interface set. `isochron_do()` orchestrates sender/receiver setup, optional VLAN or L4 mode, CPU pinning, TXTIME parameters, and stats capture; `taprio_wait_for_admin()` delegates to an external tc-testing helper script.

Dependencies: external tools `isochron`, `phc2sys`, `ptp4l`, `phc_ctl`, Python-compatible reporting workflows, and assorted harness helpers like `master_name_get`.

Integration role: centralizes all time-sync and scheduled-traffic mechanics so TSN tests stay focused on qdisc behavior.

Risks/study notes: this file mutates CPU frequency governor and scaling min frequency for timing stability, so cleanup paths are important; dynamic globals (`ptp4l_log_*`, `isochron_pid_*`) make debugging easier but also couple callers to naming conventions.
