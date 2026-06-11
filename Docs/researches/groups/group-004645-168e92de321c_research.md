## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_asymmetric.sh`
Purpose: IPv4 selftest for asymmetric VXLAN L2/L3 forwarding across a local bridge/VRF switch, a spine VRF, and a remote netns VTEP. It exercises local-to-local, local-to-remote, ARP decapsulation, and ARP suppression behavior.

Important symbols/configuration: `ALL_TESTS` selects `ping_ipv4`, `arp_decap`, `arp_suppression`. `hx_create`/`hx_destroy` build VRF-backed hosts with permanent gateway neighbors. `switch_create`/`ns_switch_create` instantiate `br1`, two VXLAN devices (`vx10` VNI 1000, `vx20` VNI 2000), SVIs `vlan10`/`vlan20`, gateway macvlans, bridge self VLANs/FDB entries, and disable `rp_filter`. `macs_populate` and `macs_initialize` preinstall VXLAN FDB and `extern_learn` neighbor state. `arp_suppression` toggles `neigh_suppress` on `vx10` and inspects remote ARP visibility with tc stats.

Dependencies: `lib.sh` helpers such as `vrf_create`, `forwarding_enable`, `in_ns`, `ping_test`, `tc_rule_stats_get`, `setup_wait`, and external commands including `ip`, `bridge`, `tc`, `arping`.

Integration role: Part of forwarding selftests validating bridge/VXLAN behavior when VLANs are terminated locally and also extended to a remote VTEP, with explicit control-plane seeding instead of dynamic learning.

Risks: Order-sensitive teardown/setup; stale neighbor/FDB state would change outcomes. ARP suppression assertions depend on tc filter counters in `ns1`. Disabling `rp_filter` is essential; missing restore paths would leak host sysctl state outside the test.

Study notes: The asymmetric design uses local SVIs as default gateways while VXLAN only extends L2 reachability for host MAC/IP entries. The ARP decap test intentionally removes SVI neighbor cache entries to ensure remote ARP frames are decapsulated and handled correctly.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_asymmetric_ipv6.sh`
Purpose: IPv6 counterpart of the asymmetric VXLAN test, validating dual-VNI bridge extension, remote reachability, and neighbor-discovery decapsulation under IPv6 transport and payloads.

Important symbols/configuration: Same structure as the IPv4 version, but `ping_ipv6` replaces `ping_ipv4`, and VXLAN devices use IPv6 underlay addresses with `udp6zerocsumrx`/`udp6zerocsumtx`. `ALL_TESTS` only includes `ping_ipv6` and `arp_decap`. `setup_prepare` additionally enables forwarding inside `ns1`.

Dependencies: `lib.sh`, `ip`, `bridge`, `tc`, `arping`. Runtime behavior relies on IPv6-capable helper functions such as `ping6_test`.

Integration role: Confirms the same asymmetric forwarding model works over IPv6 underlay/overlay, including decapsulation when remote neighbors are not preseeded.

Risks: Comments still say “ARP packets” in `arp_decap`, but the actual objects are IPv6 neighbors; readers must map this to ND behavior. Duplicate addressing on remote `vlan10`/`vlan10-v` and `vlan20`/`vlan20-v` is intentional but easy to misread.

Study notes: Compared with the IPv4 variant, this test drops ARP suppression coverage and focuses on reachability plus decap correctness. The VTEP routing remains explicit through the spine VRF rather than relying on general routing discovery.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d.sh`
Purpose: IPv4 selftest for classic 802.1d bridge mode VXLAN flooding, unicast forwarding, TTL/TOS/ECN encapsulation and decapsulation, config reapply behavior, and dynamic MAC learning.

Important symbols/configuration: `VXPORT` is parameterized and exported. `switch_create` builds `br1` with one local VTEP `vx1` and static all-zero FDB flood entries to two remote VTEPs. `ns_init_common` creates remote bridges with `vx2` and a host behind `w2`. Test helpers include `vxlan_flood_test`, `vxlan_fdb_add_del`, `vxlan_ping_test`, `vxlan_encapped_ping_do`, and `test_learning`. `reapply_config` detaches `vx1`, removes routes, then reattaches and reinstalls FDB state to test offload-sensitive sequencing.

Dependencies: `lib.sh`, `ip`, `bridge`, `tc`, `ethtool`-style stats helpers from `lib.sh`, and `$MZ` for crafted traffic.

Integration role: Broad behavioral regression suite for one-VNI bridge VXLAN underlaying two remote endpoints, including hardware/software-path-sensitive counting logic.

Risks: Counter logic is subtle; `skip_sw`/`skip_hw` fallback exists specifically to avoid double counting or missed flooded packets. Learning tests depend on timing (`sleep`, 60-second ageing). `reapply_config` includes long sleeps and assumes route/FDB propagation settles predictably.

Study notes: This is the densest VXLAN script in the set. The ECN decap path is validated by injecting hand-built UDP/VXLAN frames, not by ordinary ping traffic, so it directly probes kernel decapsulation rules and error accounting.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_ipv6.sh`
Purpose: IPv6-underlay/dual-stack-overlay version of the 802.1d VXLAN bridge test, covering IPv4 and IPv6 payload reachability, flood/unicast handling, TTL/TOS/ECN semantics, and config reapplication.

Important symbols/configuration: `source tc_common.sh` adds tc helper flags like `$TC_FLAG`. `switch_create` uses IPv6 VTEP addresses and installs clsact qdiscs on `$rp1` and `$swp1` for packet-path verification. `ping_ipv4` and `ping_ipv6` verify both encapsulation through `$rp1` and decapsulation toward `$swp1` via tc flower filters. Flood and unicast logic mirrors the IPv4-only script but matches ICMPv6 for flood accounting. `vxlan_encapped_ping_do` builds minimal IPv6-in-VXLAN payloads for ECN decap tests.

Dependencies: `lib.sh`, `tc_common.sh`, `ip`, `bridge`, `tc`, `$MZ`.

Integration role: Extends the 1d VXLAN coverage to IPv6 transport and mixed payload families, with explicit inspection of encapsulated and decapsulated packets.

Risks: The IPv6 packet builder uses compact nibble-form traffic class strings like `"0:1"`; it is easy to misread but deliberate for the raw payload template. Counter thresholds tolerate extra packets, so failures may be masked if noise grows beyond the expected slack.

Study notes: The packet-path assertions are stronger here than in the simpler ping tests: the script checks that encapsulated traffic actually exits the router-facing link and decapsulated replies exit the switch-facing link.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_port_8472.sh`
Purpose: Thin wrapper that reruns a minimal 802.1d IPv4 VXLAN test with UDP port `8472` instead of the default `4789`.

Important symbols/configuration: Overrides `VXPORT=8472`, narrows `ALL_TESTS` to `ping_ipv4`, then sources `vxlan_bridge_1d.sh`.

Dependencies: Entire behavior is inherited from `vxlan_bridge_1d.sh`.

Integration role: Regression coverage for non-default VXLAN destination port handling.

Risks: Only the basic ping path is exercised; flood, unicast, ECN, and learning behavior are not revalidated on port 8472.

Study notes: Because it sources the main script, variable override order is the whole mechanism.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_port_8472_ipv6.sh`
Purpose: IPv6/dual-stack wrapper for 802.1d VXLAN using UDP port `8472`.

Important symbols/configuration: Sets `VXPORT=8472`, keeps only `ping_ipv4` and `ping_ipv6`, then sources `vxlan_bridge_1d_ipv6.sh`.

Dependencies: Inherited from `vxlan_bridge_1d_ipv6.sh`.

Integration role: Ensures non-default VXLAN UDP port works for both IPv4 and IPv6 payload reachability under IPv6 transport.

Risks: Narrow coverage; only basic reachability is retested.

Study notes: This is a parameterized smoke test, not an independent topology definition.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q.sh`
Purpose: IPv4 selftest for VLAN-aware 802.1q bridge VXLAN with two VNIs mapped to VLAN 10 and VLAN 20, validating per-VLAN flood/unicast behavior, config reapply, learning, and PVID handling.

Important symbols/configuration: `h1_create`/`h2_create` create VLAN subinterfaces on end hosts. `switch_create` builds `br1` with `vlan_filtering 1`, `vx10` VNI 1000 mapped to VID 10 and `vx20` VNI 2000 mapped to VID 20. `vxlan_flood_test` tracks five counters: local host plus both VNIs in both remote namespaces. `test_pvid` toggles VLAN membership/PVID on `vx10` to confirm remote flooding depends on mapped ingress VID state. `test_learning` enables learning and ageing on both VXLAN devices.

Dependencies: `lib.sh`, `ip`, `bridge`, `tc`, `$MZ`.

Integration role: Main VLAN-aware VXLAN regression for per-VLAN forwarding semantics and learning across multiple remote VTEPs.

Risks: Packet classification assumes packets reach local host tagged but VXLAN devices untagged; the test mutates `$swp2` untagging temporarily to normalize capture behavior. Learning and PVID tests are highly stateful and timing-sensitive.

Study notes: Unlike the 1d case, unicast FDB programming includes `vlan $vid` on the bridge side, which is the key distinction to follow when reading failures.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_ipv6.sh`
Purpose: IPv6-underlay, dual-stack payload version of the VLAN-aware 802.1q VXLAN bridge test.

Important symbols/configuration: Hosts carry both IPv4 and IPv6 on VLAN 10 and VLAN 20. `switch_create` installs IPv6 VTEP devices with `udp6zerocsum*`, plus clsact qdiscs on `$rp1` and `$swp1` for path verification. `ping_ipv4` and `ping_ipv6` confirm encapsulation/decapsulation for each VLAN. Flood/unicast/PVID logic mirrors the IPv4 version but uses ICMPv6 counters and IPv6 destination matching where applicable.

Dependencies: `lib.sh`, `tc_common.sh`, `ip`, `bridge`, `tc`, `$MZ`.

Integration role: Extends 1q VXLAN validation to IPv6 transport with explicit checks that both VLANs and both payload families survive the path correctly.

Risks: The test matrix is larger but there is no learning test here; coverage centers on reachability/flood/PVID. As with the IPv4 version, temporary VLAN untagging on `$swp2` is critical to comparable counter collection.

Study notes: The path-verification logic uses `protocol 802.1q` flower matches on `$swp1` egress to prove decapsulated tagged traffic emerges with the expected L3 headers.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_mc_ul.sh`
Purpose: Multicast-underlay VXLAN selftest for VLAN-aware 802.1q bridging, covering IPv4 and IPv6 multicast groups, multicast routing integration, FDB-based multicast resolution, and RX/TX asymmetry cases.

Important symbols/configuration: Parameterizes `VXPORT`, IPv4 group `GROUP4`, IPv6 group `GROUP6`, and multicast-router device `IPMR`. Uses many `adf_*` helpers and `defer`, suggesting a richer automation layer from `lib.sh`. `switch_create` sets up a bridge with local multicast-capable VTEPs and dummy interfaces (`lo10`, `Xlo10`) used to force deterministic multicast route selection. `adf_install_*` helpers program multicast routes through `mc_cli` for `(S,G)`, `(*,G)`, RX-only, and separate TX/RX device cases. Tests compare packet capture counts on `h2`/`h3` or use pings to validate forwarding results.

Dependencies: `lib.sh`, `mc_cli`, `ip`, `tc`, `$MZ`, and the `adf_*`/`defer` abstractions.

Integration role: Specialized regression for VXLAN multicast flooding when replication is driven by kernel multicast routing rather than static remote lists.

Risks: Heavy dependence on external multicast control helpers and deferred cleanup semantics. The script mixes IPv4 and IPv6 multicast forwarding models, and correctness sometimes depends on carefully steering FIB lookup via dummy devices or explicit local-table multicast routes.

Study notes: The key distinction is between ordinary multicast group-based VXLAN and `mcroute` mode, where replication is resolved through multicast routing state or FDB `via` metadata rather than per-device static remote endpoints.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_port_8472.sh`
Purpose: Wrapper that reruns the minimal 1q IPv4 VXLAN test on UDP port `8472`.

Important symbols/configuration: Sets `VXPORT=8472`, reduces `ALL_TESTS` to `ping_ipv4`, then sources `vxlan_bridge_1q.sh`.

Dependencies: Inherited from `vxlan_bridge_1q.sh`.

Integration role: Smoke coverage for alternative VXLAN UDP port under VLAN-aware IPv4 bridging.

Risks: Only basic reachability is checked.

Study notes: Same override pattern as the 1d port wrapper.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_port_8472_ipv6.sh`
Purpose: Wrapper for VLAN-aware IPv6-underlay VXLAN tests on UDP port `8472`.

Important symbols/configuration: Sets `VXPORT=8472`, restricts tests to `ping_ipv4` and `ping_ipv6`, then sources `vxlan_bridge_1q_ipv6.sh`.

Dependencies: Inherited from `vxlan_bridge_1q_ipv6.sh`.

Integration role: Confirms alternate port support for dual-stack 1q VXLAN reachability.

Risks: Narrow coverage versus the full base script.

Study notes: Useful mainly as a compatibility check for legacy VXLAN port selection.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_reserved.sh`
Purpose: Negative/compatibility test for handling VXLAN reserved header bits and the `reserved_bits` device configuration mask.

Important symbols/configuration: `vxlan_header_bytes` builds raw 8-byte VXLAN headers bit-by-bit, always setting I-bit 4 and encoding the supplied VNI. `vxlan_all_reserved_bits` enumerates all non-I, non-VNI reserved bit positions. `vxlan_ping_do` injects crafted UDP/VXLAN/ICMP packets with custom VXLAN headers. `vxlan_device_add` can set a `reserved_bits` bitmap on `vx1`. `default_test`, `plain_test`, and `reserved_*_test` compare delivered packets on `$h1` against `vx1 rx errors`.

Dependencies: `lib.sh`, `ip`, `tc`, `$MZ`.

Integration role: Focused protocol-compliance/self-protection test ensuring the VXLAN receiver drops packets carrying disallowed reserved bits unless explicitly permitted.

Risks: Bitmask inversion in `reserved_test` is subtle: it computes a mask of allowed reserved positions by negating a synthetic header template. Misreading the mask logic would lead to wrong expectations about which mangled packets should pass.

Study notes: The test demonstrates that the kernel exposes a per-device `reserved_bits` accept-mask, not just hardcoded strict parsing.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_symmetric.sh`
Purpose: IPv4 symmetric VXLAN L3VNI/L2VNI selftest combining tenant VNIs for VLAN 10/20 with a separate routed VNI 4001 for cross-VTEP routing.

Important symbols/configuration: Similar topology to `vxlan_asymmetric.sh`, but `switch_create` and `ns_switch_create` add `vx4001`/`vlan4001` alongside `vx10`/`vx20`. `l2_vni_init` seeds tenant MAC/neighbor state on VNIs 1010 and 1020. `l3_vni_init` seeds FDB, neighbor, and host routes through `vlan4001` toward remote VTEP loopback IPs, using `onlink` routes in `vrf-green`.

Dependencies: `lib.sh`, `ip`, `bridge`, `tc`-style helpers indirectly, and standard namespace/VRF tooling.

Integration role: Validates symmetric VXLAN routing, where both endpoints share a dedicated L3 VNI for routed host reachability instead of relying on purely local SVIs.

Risks: Success depends on both L2 and L3 control-plane seeding. `vx4001` intentionally has no `remote` in creation; actual remote resolution comes from FDB/neighbor state, which is easy to overlook.

Study notes: This script is the clean contrast to the asymmetric version: routed cross-subnet traffic is carried over VNI 4001 instead of terminating only on local SVIs.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_symmetric_ipv6.sh`
Purpose: IPv6 transport/payload version of the symmetric VXLAN L2VNI/L3VNI test.

Important symbols/configuration: Mirrors the IPv4 symmetric script with IPv6 underlay VTEPs and IPv6 host/gateway addressing. `vx10` and `vx20` use VNIs 1010/1020; `vx4001` carries the L3 VNI. `l3_vni_init` installs `/128` host routes in `vrf-green` through `vlan4001`. `setup_prepare` enables forwarding inside `ns1`.

Dependencies: `lib.sh`, IPv6-capable `ip`/`bridge` operations.

Integration role: Confirms symmetric routed VXLAN behavior over IPv6 with explicit L2/L3 VNI separation.

Risks: As in the IPv4 version, most state is static and preinstalled; this is not exercising discovery/learning. The switch-side port VLAN assignments are added later in `switch_create`, so ordering matters.

Study notes: Compare with `vxlan_asymmetric_ipv6.sh` to understand the architectural difference between local SVI routing and routed overlay VNI forwarding.

## `sources/bpf-next/tools/testing/selftests/net/fq_band_pktlimit.sh`
Purpose: Standalone shell test for fq qdisc per-band packet limits using delayed transmit (`SO_TXTIME`) traffic.

Important symbols/configuration: Creates a dummy interface, assigns IPv6, installs `fq` with `limit 10`, sends 20 UDP packets twice on the default band and once on priority band 7 using `./cmsg_sender`, then reads `tc -s qdisc` “Sent” lines into `OUT1`-`OUT4`. Expected behavior is 10 queued/10 dropped on first band, then 20 more drops on same band, then an independent 10 queued/10 dropped on the other band, followed by 20 eventual sends after sleeping.

Dependencies: `ip`, `tc`, helper binaries `in_netns.sh` and `cmsg_sender`.

Integration role: Regression test for qdisc accounting and admission control, specifically that the configured packet limit applies per band rather than globally.

Risks: String-matching against `tc -s` output is brittle. Timing depends on `DELAY=400000` and `sleep 0.6` being sufficient for queued packets to release.

Study notes: The private-netns re-exec pattern is used to avoid polluting the caller namespace without implementing explicit cleanup logic.

## `sources/bpf-next/tools/testing/selftests/net/gre_gso.sh`
Purpose: GRE GSO/TSO functional test that copies a large random file over TCP through GRE tunnels and checks it works with NIC TSO both enabled and disabled.

Important symbols/configuration: `setup` creates `ns1`, a veth pair, and a 2 MiB random temp file. `get_linklocal` extracts link-local IPv6 addresses for the underlay. `gre_create_tun` picks `gre` or `ip6gre` based on whether the local address looks IPv4 or not. `gre_gst_test_checks` launches a `socat` TCP listener, copies the temp file once with `tso on` and once with `tso off`, and logs both results. `gre6_gso_test` actually exercises GRE-over-IPv6 underlay with both IPv4 and IPv6 overlay addresses on `gre1`.

Dependencies: `lib.sh`, `ip`, `socat`, `ethtool`, `dd`, and namespace helpers such as `setup_ns`.

Integration role: Simple end-to-end validation that segmentation offload interactions do not break GRE data transfer.

Risks: Variable scoping is loose; `gre_gst_test_checks` uses `port` from the caller. Busy-wait listener setup uses `ss` polling and a shell variable `i` without initialization, which is harmless but sloppy. Cleanup kills only one background `PID`.

Study notes: Despite the name `gre_gso_test`, the actual path is GRE over IPv6 transport; there is no separate IPv4-underlay case in the visible code.

## `sources/bpf-next/tools/testing/selftests/net/gre_ipv6_lladdr.sh`
Purpose: Tests how GRE-family devices generate IPv6 link-local addresses and multicast routes under different `addr_gen_mode` settings.

Important symbols/configuration: `setup_basenet` seeds loopback IPv4/IPv6 underlay addresses in `NS0`. `test_gre_device` creates a `gre`, `gretap`, `ip6gre`, or `ip6gretap` device with specified `local`/`remote` underlay endpoints and mode `eui64`, `none`, `stable-privacy`, or `random`. It sets `net.ipv6.conf.gretest.addr_gen_mode`, optionally initializes `stable_secret`, then checks for scope-link `fe80::` address generation and presence of the `ff00::/8` local multicast route via `check_ipv6_device_config`. It also tests enabling LL generation after the device is already up.

Dependencies: `lib.sh`, `ip`, `sysctl`, `grep`, namespace helper `setup_ns`.

Integration role: Validates GRE netdevice IPv6 autoconfiguration behavior independently of data-plane traffic.

Risks: The script assumes `random` mode also marks the address with `stable-privacy` in `ip -6 addr show`, which is kernel behavior-dependent. Testing uses grep/return-code logic rather than parsing structured output.

Study notes: The important distinction is not payload transport, but how GRE device creation interacts with generic IPv6 per-device address-generation policy.

## `sources/bpf-next/tools/testing/selftests/net/hsr/Makefile`
Purpose: Declares the HSR/PRP selftest shell programs and shared helper file for kselftest build/run integration.

Important symbols/configuration: `TEST_PROGS` lists `hsr_ping.sh`, `hsr_redbox.sh`, `link_faults.sh`, and `prp_ping.sh`. `TEST_FILES += hsr_common.sh`. Includes the common harness `../../lib.mk`.

Dependencies: kselftest make infrastructure in `lib.mk`.

Integration role: Makes the HSR directory consumable by the kernel selftests framework.

Risks: None in logic; it is purely declarative.

Study notes: `hsr_common.sh` is shipped as a support file, not an executable test entry.

## `sources/bpf-next/tools/testing/selftests/net/hsr/hsr_common.sh`
Purpose: Shared shell helpers for HSR/PRP tests, mostly around ping execution, IPv6 gating, and failure handling.

Important symbols/configuration: `is_v6` detects `:` in an address. `do_ping` runs a short 2-packet ping and marks global `ret` on failure. `do_ping_long` runs 10 pings and validates exactly `10 transmitted 10 received 0% loss`, explicitly rejecting duplicates. `stop_if_error` exits early if the shared `ret` was set. `check_prerequisites` only checks availability of `ip`.

Dependencies: `../lib.sh`, `ip`, `ping`, optional IPv6 support controlled by the caller’s `ipv6` boolean.

Integration role: Centralizes repetitive validation for HSR/PRP scripts so they can focus on topology setup.

Risks: `do_ping_long` parses localized ping output by forcing `LANG=C`, but still relies on exact wording and field positions. IPv6 tests silently no-op when the caller’s `ipv6` flag is false.

Study notes: The shared `ret` global is the main control channel across these scripts.

## `sources/bpf-next/tools/testing/selftests/net/hsr/hsr_ping.sh`
Purpose: End-to-end HSR ping validation for HSR version 0 and version 1, with optional VLAN subinterface coverage and optional IPv4-only mode.

Important symbols/configuration: `setup_hsr_interfaces` creates a 3-node HSR ring in three namespaces and builds `hsr1`/`hsr2`/`hsr3` with configurable `version`. `do_ping_tests` performs initial full-mesh pings, waits for `/sys/kernel/debug/hsr/.../node_table` entries to merge, then runs longer duplicate-sensitive ping tests. `setup_vlan_interfaces` adds VLAN ID 2 over the HSR master on all nodes. `run_vlan_tests` checks `ethtool -k ... vlan-challenged` before attempting VLAN tests.

Dependencies: `hsr_common.sh`, `ip`, `ethtool`, HSR debugfs node tables.

Integration role: Primary functional regression for HSR control/data plane, including duplicate suppression after node-table convergence.

Risks: The node-table merge wait depends on debugfs path availability and a sentinel MAC of `00:00:00:00:00:00`. VLAN test gating looks inverted at first glance but intentionally runs when `vlan-challenged` is `off`.

Study notes: The longer ping phase exists specifically because duplicates are expected before supervision frames have merged node identities.

## `sources/bpf-next/tools/testing/selftests/net/hsr/hsr_redbox.sh`
Purpose: Validates HSR RedBox/interlink behavior connecting an HSR ring to SAN hosts through a bridge.

Important symbols/configuration: `setup_hsr_interfaces` builds namespaces `ns1`..`ns5`, with `ns1` as HSR node, `ns2` as RedBox HSR node with `interlink ns2eth3`, `ns3` as a bridge joining the interlink and two SAN links, and `ns4`/`ns5` as SAN endpoints. `do_complete_ping_test` checks connectivity between HSR nodes, between SANs, and across HSR-to-SAN boundaries, then reruns long pings after a fixed 5-second wait.

Dependencies: `hsr_common.sh`, `ip`, HSR support in iproute2 with `INTERLINK` support.

Integration role: Specialized topology test for RedBox bridging semantics rather than plain HSR ring behavior.

Risks: It hard-exits if `ip link help hsr` does not mention `INTERLINK`. There is no IPv6 path here; `ipv6=false` is fixed.

Study notes: This script tests mixed HSR/SAN forwarding through a bridge, not only redundancy inside the HSR fabric.

## `sources/bpf-next/tools/testing/selftests/net/hsr/link_faults.sh`
Purpose: Stress-style resilience tests for HSRv0, HSRv1, and PRP under cut links, packet loss, high loss, and reordering.

Important symbols/configuration: `ALL_TESTS` enumerates scenario/protocol combinations. `setup_hsr_topo` builds a 3-node HSR ring; `setup_prp_topo` builds a 2-node dual-link PRP topology. `wait_for_hsr_node_table` blocks until debugfs node tables contain merged entries. `check_ping` sends 400 pings at 10 ms intervals and parses duplicates/loss. Fault injection uses `tc netem` on one or both slave links, or asynchronously brings one link down during a running ping.

Dependencies: `../lib.sh`, `ip`, `tc`, HSR debugfs.

Integration role: Regression coverage for recovery/duplicate-elimination properties under degraded link conditions rather than simple connectivity.

Risks: Duplicate allowances are hardcoded (`40`) and rely on timing assumptions from `netem` delay and ping interval. The tests accept duplicates up to a threshold rather than asserting exact counts.

Study notes: The comment explains why a 50 ms base delay is chosen: it deliberately creates queueing so reordering can be observed.

## `sources/bpf-next/tools/testing/selftests/net/hsr/prp_ping.sh`
Purpose: Baseline PRP connectivity and duplicate-suppression tests, with optional IPv4-only mode and VLAN subinterface coverage.

Important symbols/configuration: `setup_prp_interfaces` builds two namespaces linked by two veth pairs and creates `prp1`/`prp2` as `type hsr ... proto 1`. `do_ping_tests` runs initial and long pings for IPv4 and IPv6. `setup_vlan_interfaces` adds VLAN ID 2 over the PRP master devices. `run_vlan_ping_tests` uses `ethtool` `vlan-challenged` feature state to decide whether VLAN testing is possible.

Dependencies: `hsr_common.sh`, `ip`, `ethtool`.

Integration role: PRP analogue of `hsr_ping.sh`, but with a simpler two-node topology.

Risks: Same string-parsing caveats as other ping-based scripts. No debugfs convergence wait exists here, so behavior assumes PRP does not need the same merge stabilization step.

Study notes: PRP is modeled through the HSR device type with `proto 1`, which is the main implementation detail to remember.

## `sources/bpf-next/tools/testing/selftests/net/hwtstamp_config.c`
Purpose: Small userspace utility to get or set NIC hardware timestamp configuration via `SIOCGHWTSTAMP`/`SIOCSHWTSTAMP`.

Important symbols/configuration: `lookup_value`/`lookup_name` map between case-insensitive strings and enum values. `tx_types[]` covers `OFF`, `ON`, `ONESTEP_SYNC`; `rx_filters[]` covers the common PTP-related `HWTSTAMP_FILTER_*` constants. `usage()` prints accepted names. `main()` accepts either `if_name` for get-only or `if_name tx_type rx_filter` for set, opens an `AF_INET/SOCK_DGRAM` socket, fills `struct ifreq` and `struct hwtstamp_config`, performs the ioctl, then prints resolved values or raw integers.

Dependencies: libc, Linux UAPI headers `linux/net_tstamp.h` and `linux/sockios.h`, and `kselftest.h` for `ARRAY_SIZE`.

Integration role: Utility-style selftest companion for validating timestamp configuration interfaces from userspace.

Risks: Uses `strcpy` into `ifr.ifr_name`, but guards length with `strlen(argv[1]) >= IFNAMSIZ`, so overflow is avoided. It only exposes enum names present in the compile-time headers; unknown newer kernel values print numerically.

Study notes: This is not a full automated pass/fail test; it is a manual/programmable probe for the hwtstamp ioctl ABI.

## `sources/bpf-next/tools/testing/selftests/net/icmp.sh`
Purpose: Verifies that an ICMP unreachable generated in a namespace with no IPv4 address uses RFC 7600 dummy source address `192.0.0.8` instead of `0.0.0.0`.

Important symbols/configuration: Builds two namespaces joined by a veth, assigns only IPv6 addressing to `ns2`, installs v4-via-v6 routes between them, and enables `net.ipv4.ip_forward=1` plus `icmp_ratelimit=0` on `ns2`. It then pings an unreachable IPv4 destination from `ns1` while `tcpdump` captures the returned ICMP error, parses the source IP with `awk`, and compares it to `192.0.0.8`.

Dependencies: `lib.sh`, `ip`, `ping`, `tcpdump`, `awk`.

Integration role: Narrow regression for IPv4 ICMP source-address selection in unusual IPv4-over-IPv6 forwarding setups.

Risks: Output parsing depends on tcpdump’s format. The test races a background ping against a capture with timeout, though the explicit timeout mitigates hangs.

Study notes: The topology is intentionally sparse: the absence of any IPv4 address in `ns2` is the behavior trigger.

## `sources/bpf-next/tools/testing/selftests/net/icmp_redirect.sh`
Purpose: Complex IPv4/IPv6 redirect and PMTU exception test, with and without VRF, and with legacy routes or nexthop objects.

Important symbols/configuration: `setup()` creates namespaces `h1`, `h2`, `r1`, `r2`, sysctl-tunes hosts to accept redirects and routers to forward/send redirects, and optionally creates VRF `red` on `h1`. It builds a bridged shared segment between `h1`, `r1`, and `r2`, plus a routed link `r1`-`r2` and `r2`-`h2`. `initial_route_legacy`/`replace_route_legacy` and `initial_route_new`/`replace_route_new` program either conventional routes or nexthop IDs so `r1` first routes to `h2` via `eth1`, then changes to redirect via `r2` on the shared segment. `change_h2_mtu` induces PMTU exceptions. `check_exception` inspects cached route entries on `h1` for `redirected` and/or `mtu` state.

Dependencies: `lib.sh`, `ip`, `ping`/`ping6` (or `ping` fallback), VRF and nexthop object support, sysctls, `grep`, `awk`.

Integration role: Regression for host redirect caching semantics and their interaction with PMTU exceptions across IPv4/IPv6, VRF, and route programming modes.

Risks: Output parsing of `ip route get` and `ip -6 route get` is version-sensitive. Some IPv6 checks are marked XFAIL via `log_test`’s `xfail` path. The script is timing-dependent because it relies on kernel cache state after pings and MTU changes.

Study notes: The core scenario is “redirect first, then MTU” and the reverse. The test is less about raw forwarding and more about exception-cache composition and reset behavior.
