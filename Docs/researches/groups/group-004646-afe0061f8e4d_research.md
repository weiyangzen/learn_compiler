## `sources/bpf-next/tools/testing/selftests/net/icmp_rfc4884.c`
- Purpose: kselftest harness case for RFC 4884 ICMP/ICMPv6 extended error parsing on the socket error queue, especially `ee_rfc4884.len` offset reporting and `SO_EE_RFC4884_FLAG_INVALID`.
- Important symbols:
  - `ip_case_info` abstracts IPv4 vs IPv6 socket domain, sockopts (`IP_RECVERR[_RFC4884]`, `IPV6_RECVERR[_RFC4884]`), raw protocol, packet builder, and minimum payload threshold.
  - Packet builders: `build_orig_dgram_v4/v6()`, `build_rfc4884_ext()`, `build_icmpv4_pkt()`, `build_icmpv6_pkt()`.
  - Validation path: `check_rfc4884_offset()` reads `MSG_ERRQUEUE`, filters matching control messages, checks offset and invalidity flag.
- Configuration/test matrix: many `FIXTURE_VARIANT_ADD` cases cover IPv4/IPv6, extension present/absent, payload below/at/above 128-byte original datagram threshold, bad extension checksum, and bad object lengths.
- Dependencies/integration:
  - Uses `../kselftest_harness.h`.
  - Relies on raw sockets plus a private network namespace (`unshare(CLONE_NEWNET)`) with loopback brought up via `bringup_loopback()`.
  - Sends crafted ICMP/ICMPv6 errors into loopback and inspects kernel error queue behavior on a bound UDP socket.
- Risks/notes:
  - Checksum code is simplified and intentionally local to the crafted packets; behavior depends on kernel raw-socket acceptance of these frames.
  - `build_orig_dgram_v4()` computes IPv4 header checksum without explicitly zeroing fields first, but caller `build_icmpv4_pkt()` clears the whole packet buffer before construction.
  - Study the semantic difference in offset units: RFC4884 offset becomes payload length only when extension exists and original datagram length reaches the minimum threshold.

## `sources/bpf-next/tools/testing/selftests/net/in_netns.sh`
- Purpose: tiny helper to run an arbitrary command inside a fresh network namespace with loopback enabled.
- Important symbols/configuration:
  - Namespace name: `NETNS="ns-$(mktemp -u XXXXXX)"`.
  - `setup()` creates namespace and brings `lo` up.
  - `cleanup()` deletes namespace; installed via `trap cleanup EXIT`.
- Dependencies/integration:
  - Depends on `ip netns`.
  - Used by wrapper scripts to isolate sysctl state or per-test kernel namespace state.
- Risks/notes:
  - Uses `mktemp -u`, so namespace name allocation is not race-safe.
  - Assumes `ip netns del` succeeds on exit; no `|| true` fallback.
  - Good reusable pattern for selftests that only need namespace isolation and no topology.

## `sources/bpf-next/tools/testing/selftests/net/io_uring_zerocopy_tx.c`
- Purpose: userspace transmitter benchmark/selftest for `io_uring` send, send zerocopy, and fixed-buffer zerocopy on TCP/UDP over IPv4/IPv6.
- Important symbols/configuration:
  - Modes: `MODE_NONZC`, `MODE_ZC`, `MODE_ZC_FIXED`, `MODE_MIXED`.
  - Runtime knobs are globals parsed from CLI: `cfg_mode`, `cfg_nr_reqs`, `cfg_family`, `cfg_payload_len`, `cfg_port`, `cfg_runtime_ms`, `cfg_cork`.
  - `do_tx()` drives the test: queue init, optional buffer registration, request submission loop, CQE/notification accounting, throughput printout.
  - Uses `IORING_CQE_F_MORE` and `IORING_CQE_F_NOTIF` to validate zerocopy completion semantics.
- Dependencies/integration:
  - Depends on `io_uring/mini_liburing.h`.
  - Consumed by `io_uring_zerocopy_tx.sh`, which supplies peer namespaces and a receiver (`msg_zerocopy`).
  - Socket destination state comes from `cfg_dst_addr` populated by `parse_opts()`.
- Risks/notes:
  - `MSG_WAITALL` as send flags is unusual; here it mainly exercises kernel path rather than representing normal application use.
  - `MODE_MIXED` randomly chooses among 0..2, so it never emits mixed-mode notification tags distinct from `ZC_TAG`.
  - Completion logic is strict and exits on any unexpected CQE shape, which is useful for regression detection but not resilient to API evolution.
  - Study `compl_cqes` handling: normal send CQEs with `F_MORE` increment outstanding notifications; notification CQEs decrement without counting toward send completions.

## `sources/bpf-next/tools/testing/selftests/net/io_uring_zerocopy_tx.sh`
- Purpose: orchestrates two namespaces and runs the transmitter/receiver pair for zerocopy transmit modes over IPv4/IPv6 and TCP/UDP.
- Important symbols/configuration:
  - Binaries: `BIN_TX=./io_uring_zerocopy_tx`, `BIN_RX=./msg_zerocopy`.
  - Creates `NS1` and `NS2`, a `veth0` pair with jumbo MTU `65535`, fixed MACs, and fixed IPv4/IPv6 addresses.
  - Auto mode: with no args, loops over IP versions and modes `1..3`, invoking UDP then TCP subtests.
  - Temporarily forces `kernel.io_uring_disabled=0` if needed.
- Dependencies/integration:
  - Hard-depends on `ip`, `sysctl`, and the two test binaries.
  - Receiver is started in `NS2`; sender in `NS1`; `RXMODE` may differ from transmit mode for packet/raw_hdrincl cases.
- Risks/notes:
  - Cleanup deletes namespaces unconditionally; partial setup failure may emit noisy cleanup errors.
  - `EXTRA_ARGS` is expanded unquoted in `do_test()`, which is intentional for option forwarding but shell-sensitive.
  - This script is the topology/setup half; correctness of data-path assertions is delegated to `msg_zerocopy` and sender exit status.

## `sources/bpf-next/tools/testing/selftests/net/ioam6.sh`
- Purpose: large shell harness for IPv6 IOAM selftests, covering local configuration validation plus output-node and transit-node packet behavior.
- Important symbols/configuration:
  - Static `ALPHA` and `BETA` arrays encode expected IOAM identities, namespace data, schema IDs, and schema payload; comments warn they must stay synchronized with `ioam6_parser.c`.
  - Test groups: `TESTS_LOCAL`, `TESTS_OUTPUT`, `TESTS_INPUT`.
  - `setup()` builds a 3-namespace topology: Alpha (encapsulator), Beta (transit), Gamma (receiver/parser).
  - `run_test()` launches `./ioam6_parser` in Gamma, then emits `ping6` from Alpha.
  - `bit2type`/`bit2size` model trace-type bit encodings and expected byte costs.
- Dependencies/integration:
  - Sources `lib.sh`; visible code uses helpers such as `setup_ns`, `cleanup_ns`, and kselftest status vars.
  - Requires `ip` with `ioam` subcommands and a kernel/iproute2 that support `encap ioam6`.
  - Uses `ip6_tunnel` availability probing to decide whether encap-mode tests can run.
- Integration role:
  - Shell side programs sysctls, namespaces, routes, and trace options; semantic packet validation is delegated to `ioam6_parser.c`.
- Risks/notes:
  - The script intentionally mutates live route entries repeatedly; cleanup/restore of route state is critical and mostly done inline after each test.
  - Some tests depend on exact `ip` command failure modes for validation.
  - Study the distinction between OUTPUT tests (Alpha inserts) and INPUT tests (Beta appends/handles overflow/disable cases).

## `sources/bpf-next/tools/testing/selftests/net/ioam6_parser.c`
- Purpose: packet-level validator for IOAM6 packets emitted by `ioam6.sh`, using an AF_PACKET socket to inspect final IPv6+HBH+IOAM bytes.
- Important symbols/configuration:
  - `ioam_config` plus static `node1`/`node2` mirror Alpha/Beta values from the shell script.
  - Huge enum of `TEST_OUT_*` / `TEST_IN_*` IDs; `str2id()` maps shell test names to IDs.
  - `check_header()` validates namespace/type plus `overflow`, `nodelen`, `remlen` for each scenario.
  - `check_data()` walks trace payload according to IOAM trace bits and expected node config.
- Dependencies/integration:
  - Depends on Linux UAPI structs from `<linux/ioam6.h>` and `<linux/ipv6.h>`.
  - Called by `ioam6.sh` with eight positional args: interface, test name, src, dst, trace type, trace size, namespace, mode.
  - Binds AF_PACKET/SOCK_DGRAM to `ETH_P_IPV6` and filters packets in userspace.
- Risks/notes:
  - `str2id()` is long and manually synchronized with shell-generated test names; drift is a maintenance hazard.
  - Padding checks use chained `&&` in some places, so they only fail if all bytes are wrong, not if any single byte is wrong.
  - `ipv6_addr_equal()` compares raw `s6_addr32`; correctness assumes standard `struct in6_addr` layout from kernel headers.
  - Good study target for exact IOAM trace field decoding and how shell-driven tests map into byte-level expectations.

## `sources/bpf-next/tools/testing/selftests/net/ip6_gre_headroom.sh`
- Purpose: regression smoke test that the first mirrored packet through IPv6 GRE-like devices has sufficient skb headroom and does not panic.
- Important symbols/configuration:
  - Builds local topology with `h1/swp1` and `h3/swp3`, plus `vrf` device `vh3`.
  - Creates two tunnel devices: `er6` (`ip6erspan`) and `gt6` (`ip6gretap`).
  - `test_headroom()` attaches a `tc matchall` ingress filter on `swp1` with `mirred egress mirror dev $tundev`, sends one ping, deletes filter, and treats “no panic” as pass.
- Dependencies/integration:
  - Uses `tc`, `ip`, `ping`; no `lib.sh`.
  - Pure shell smoke test; no explicit packet inspection.
- Risks/notes:
  - This is crash-oriented, not assertion-rich; a silent functional bug that does not panic could pass.
  - Device teardown assumes setup completed enough for names to exist.

## `sources/bpf-next/tools/testing/selftests/net/ip6_tunnel.sh`
- Purpose: basic connectivity test for IPv4-over-IPv6 (`ipip6`) and IPv6-over-IPv6 (`ip6ip6`) tunnels.
- Important symbols/configuration:
  - Two namespaces with a veth transport link.
  - In `ns1`/`ns2`, creates `tunnel4` and `tunnel6` using `ip6tnl` with fixed local/remote IPv6 transport addresses.
  - Verifies reachability with one IPv4 ping and one IPv6 ping through the tunnels.
- Dependencies/integration:
  - Sources `lib.sh` for `setup_ns`, `cleanup_all_ns`.
  - Uses `set -e`, so any failed command aborts the test immediately.
- Risks/notes:
  - Very narrow coverage: only symmetric static tunnels and single-packet reachability.
  - Good minimal reference for `ip6tnl mode ipip6` and `mode ip6ip6` command syntax.

## `sources/bpf-next/tools/testing/selftests/net/ip_defrag.c`
- Purpose: raw-fragment generator and UDP receiver validator for IPv4/IPv6 reassembly, including overlap and duplicate-fragment cases.
- Important symbols/configuration:
  - CLI flags control IPv4/IPv6 selection, overlap mode, permissive mode, verbosity.
  - Core state: `udp_payload`, `ip_frame`, `payload_len`, `max_frag_len`, counters, and random `seed`.
  - Checksums: `raw_checksum()`, `udp_checksum()`, `udp6_checksum()`.
  - Fragment emission: `send_fragment()` and `send_udp_frags()`, including odd/even reordering, duplicate fragments, “runs”, and deliberate overlap injection.
  - `recv_validate_udp()` enforces either successful reassembly or expected timeout in overlap cases.
- Dependencies/integration:
  - Used by `ip_defrag.sh` inside a prepared namespace with defrag-related sysctls.
  - Uses raw IP sockets for transmit and UDP sockets for receive on loopback-derived addresses.
- Risks/notes:
  - Overlap logic is intentionally probabilistic; failures may need the printed seed for reproduction.
  - IPv4 raw sends tolerate `EPERM` as non-fatal in some paths, implying environmental variance.
  - Study `cfg_permissive`: it exists specifically for nf_conntrack overlap behavior where some invalid packets may be dropped before reassembly.

## `sources/bpf-next/tools/testing/selftests/net/ip_defrag.sh`
- Purpose: shell wrapper that configures namespace/sysctls and runs multiple IPv4/IPv6 fragmentation and overlap scenarios, including nf_conntrack reassembly.
- Important symbols/configuration:
  - Loads `nf_defrag_ipv6`.
  - Creates one transient namespace, enables loopback, and sets low fragment timeouts plus large thresholds for both native IP defrag and netfilter conntrack defrag.
  - Runs `./ip_defrag` with `-4`, `-4o`, `-6`, `-6o`, then after adding an ip6tables conntrack rule, reruns IPv6 tests including permissive overlap mode `-6op`.
- Dependencies/integration:
  - Depends on `ip`, `sysctl`, `ip6tables`, `modprobe`, and the compiled `ip_defrag`.
- Risks/notes:
  - Uses `mktemp -u` for namespace naming.
  - Test semantics are split: shell handles sysctl/kernel-path selection; C binary handles payload integrity and timeout expectations.

## `sources/bpf-next/tools/testing/selftests/net/ip_local_port_range.c`
- Purpose: kselftest coverage for per-socket `IP_LOCAL_PORT_RANGE` behavior across IPv4/IPv6 and TCP/UDP/SCTP/MPTCP.
- Important symbols/configuration:
  - `pack_port_range()` / `unpack_port_range()` encode the low/high 16-bit ports into a 32-bit sockopt payload.
  - Helpers: `get_so_domain()`, `bind_to_loopback_any_port()`, `get_sock_port()`, `get_ip_local_port_range()`.
  - Fixture variants cover AF_INET/AF_INET6 with stream/datagram plus SCTP and MPTCP stream protocols.
  - Tests cover invalid sockopt sizes/values, out-of-netns-range behavior, single-port ranges, full exhaustion of 8 ports, late bind with `IP_BIND_ADDRESS_NO_PORT`, and `getsockopt()` round-trip.
- Dependencies/integration:
  - Uses `kselftest_harness.h`.
  - Assumes namespace-level ephemeral range is preset to `[40000, 49999]`; wrapper script establishes that invariant.
- Risks/notes:
  - `late_bind` test intentionally expects SCTP failures via `XFAIL_ADD`.
  - Socket creation for `late_bind` hardcodes protocol `0`, so it exercises plain TCP/UDP behavior even in variants where protocol is specialized elsewhere.
  - Good study case for how per-socket range interacts with clamping, bind exhaustion, and late port assignment.

## `sources/bpf-next/tools/testing/selftests/net/ip_local_port_range.sh`
- Purpose: runs `ip_local_port_range` inside a fresh namespace with required sysctl state.
- Important symbols/configuration:
  - Uses `./in_netns.sh`.
  - Enables `net.mptcp.enabled=1`.
  - Sets `net.ipv4.ip_local_port_range="40000 49999"`.
- Dependencies/integration:
  - Thin wrapper around the compiled `./ip_local_port_range` test binary.
- Risks/notes:
  - The C test’s assumptions are invalid without this wrapper; direct execution would be misleading.

## `sources/bpf-next/tools/testing/selftests/net/ipsec.c`
- Purpose: extensive XFRM/IPsec selftest that creates isolated namespaces and veth links, then exercises tunnel setup, state/policy netlink operations, event monitoring, ping-through-tunnel behavior, and some compat-structure-sensitive netlink paths.
- Important symbols/configuration:
  - Namespace setup: `init_namespaces()`, `veth_add()`, `init_child()`, `tunnel_set_route()`.
  - Netlink helpers: `rtattr_pack()`, `rtattr_begin()/end()`, `netlink_check_answer()`, `netlink_sock[_bind]()`.
  - XFRM operations: `xfrm_state_add/check/del`, `xfrm_policy_add/del`, `xfrm_prepare`, `xfrm_set`, `xfrm_cleanup`, `xfrm_state_allocspi`, `xfrm_monitor_acquire`, `xfrm_expire_state/policy`, `xfrm_spdinfo_attrs`.
  - Multi-process orchestration: test plan flows through pipes to child/grandchild pairs; results flow back through `results_fd`.
  - Algorithm matrix is encoded in `ah_list`, `comp_list`, `e_list`, `ae_list`; `proto_plan` and `compat_plan` drive kselftest planning.
- Dependencies/integration:
  - Uses `kselftest.h`, raw netlink/XFRM UAPI, socketpair-based control channels, and private network namespaces.
  - Parent writes descriptors; children execute the actual network/XFRM operations and report pass/fail.
- Risks/notes:
  - Large manual netlink message construction means ABI/layout sensitivity is central; comments explicitly discuss 32-bit vs 64-bit UABI differences.
  - `netlink_sock()` increments `seq_nr` incorrectly via `seq_nr++` when socket already exists; harmless here because callers usually keep one socket/seq pair, but it is easy to misread.
  - Some algorithm lists include entries unsupported on some kernels; failures therefore reflect actual backend availability or kernel regressions.
  - Study the process model first: parent namespace owns orchestration, child A initiates and validates tunnel traffic, child B mirrors control actions and replies.

## `sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel.c`
- Purpose: datapath test for `IPV6_FLOWINFO` ancillary data on send and receive, including auto-flowlabel behavior, ping sockets, and `IPV6_FLOWINFO_SEND`.
- Important symbols/configuration:
  - Global knobs: `cfg_label`, `use_ping`, `use_flowinfo_send`.
  - `flowlabel_get()` provisions a label through `IPV6_FLOWLABEL_MGR` before datapath testing.
  - `do_send()` optionally attaches an `IPV6_FLOWINFO` cmsg or uses `sin6_flowinfo` when `IPV6_FLOWINFO_SEND` is enabled.
  - `do_recv()` validates received flowlabel cmsg and payload.
  - `get_autoflowlabel_enabled()` reads `/proc/sys/net/ipv6/auto_flowlabels`.
- Dependencies/integration:
  - Used by `ipv6_flowlabel.sh`; runs in a dedicated namespace to avoid label DB conflicts.
  - Uses loopback IPv6 UDP or ICMPv6 ping sockets.
- Risks/notes:
  - For ping-socket mode, sender and receiver share one socket (`fdr = fdt`), which intentionally changes normal send/recv structure.
  - Behavior depends on global sysctls (`auto_flowlabels`, `flowlabel_reflect`, `ping_group_range`) that the wrapper script sets per case.
  - Useful study point: difference between explicit send cmsg flowlabeling and kernel-assigned auto-flowlabels.

## `sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel.sh`
- Purpose: namespace-isolated wrapper for IPv6 flowlabel management and datapath tests under several sysctl configurations.
- Important symbols/configuration:
  - Runs `./ipv6_flowlabel_mgr`.
  - Runs `./ipv6_flowlabel` with auto-flowlabels off, on, ping-socket mode, `IPV6_FLOWINFO_SEND`, and combined ping-socket+flowinfo-send.
  - Uses `./in_netns.sh` for each scenario to avoid shared label-manager DB conflicts.
- Dependencies/integration:
  - Requires the two compiled binaries and `sysctl`.
- Risks/notes:
  - The script is primarily isolation/config glue; the interesting behavioral assertions live in the two C programs.

## `sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel_mgr.c`
- Purpose: management-plane test for `IPV6_FLOWLABEL_MGR`, covering label creation, sharing semantics, release, linger, and process/user visibility rules.
- Important symbols/configuration:
  - Helpers: `flowlabel_get()`, `flowlabel_put()`.
  - Test driver: `run_tests(int fd)` with verbose `explain()` and assertion wrappers `expect_pass` / `expect_fail`.
  - Exercises share modes `IPV6_FL_S_ANY`, `IPV6_FL_S_EXCL`, `IPV6_FL_S_USER`, `IPV6_FL_S_PROCESS`.
  - Optional long-running mode checks linger reuse after `FL_MIN_LINGER`.
- Dependencies/integration:
  - Invoked by `ipv6_flowlabel.sh` inside isolated namespaces.
  - Uses forked children to verify user/process scoping.
- Risks/notes:
  - Uses `setuid(USHRT_MAX)` to simulate another user; if that fails, the child test is skipped informally rather than hard-failed.
  - Assertions are inverted via `__expect(x)` macro style, so read carefully: `expect_pass()` expects syscall return 0, `expect_fail()` expects nonzero.

## `sources/bpf-next/tools/testing/selftests/net/ipv6_force_forwarding.sh`
- Purpose: functional shell test for IPv6 per-interface `force_forwarding` overriding global forwarding disablement.
- Important symbols/configuration:
  - Three namespaces form sender/router/receiver with two veth pairs.
  - Router namespace globally sets `net.ipv6.conf.all.forwarding=0`.
  - Test 1 expects ping failure with `force_forwarding=0` on both router interfaces.
  - Test 2 expects ping success with `force_forwarding=1` on both interfaces.
- Dependencies/integration:
  - Sources `lib.sh` for namespace helpers and kselftest skip code.
- Risks/notes:
  - Treats presence of `/proc/sys/net/ipv6/conf/veth21/force_forwarding` as feature detection.
  - Only tests end-to-end forwarding outcome; does not inspect forwarding state interactions beyond basic success/failure.

## `sources/bpf-next/tools/testing/selftests/net/ipv6_fragmentation.c`
- Purpose: focused regression test for a historical IPv6 UDP fragmentation bug where oversized sends returned `EMSGSIZE` instead of fragmenting.
- Important symbols/configuration:
  - `setup()` unshares a net namespace, lowers loopback MTU to `1500`, and brings `lo` up.
  - `main()` sends an `8192`-byte UDP datagram to `::1:9` with `sendmsg()`, retrying on `EADDRNOTAVAIL` until link-local setup is ready.
- Dependencies/integration:
  - Uses `kselftest.h`.
  - Self-contained; no shell harness shown here.
- Risks/notes:
  - Very narrow by design: pass criterion is successful oversized UDP send on loopback after MTU reduction.
  - Regression context in comments is valuable study material; implementation intentionally stays minimal.

## `sources/bpf-next/tools/testing/selftests/net/ipv6_route_update_soft_lockup.sh`
- Purpose: stress test for a potential kernel soft lockup during frequent IPv6 route refresh while high-rate TCP traffic is in flight.
- Important symbols/configuration:
  - Duration and churn knobs: `TEST_DURATION=300`, `ROUTING_TABLE_REFRESH_PERIOD=0.01`, `IPV6_NEXTHOP_ADDR_COUNT=128`, `IPERF3_BITRATE=300m`.
  - Topology: `source_ns` and `sink_ns` connected by one veth; sink loopback hosts service IP, while many nexthop IPv6 addresses are installed on sink veth.
  - `test_soft_lockup_during_routing_table_refresh()` starts multiple `iperf3` servers/clients and a background loop that repeatedly adds/deletes a multipath route to the sink loopback IP.
  - Temporarily sets `kernel.softlockup_panic=1` so a detected lockup panics instead of leaving the host in a degraded state.
- Dependencies/integration:
  - Sources `lib.sh` for namespace helpers and `wait_local_port_listen`.
  - Requires `iperf3`, `bc`, `nproc`, `sysctl`, and root.
- Risks/notes:
  - This is intentionally invasive and host-affecting; comments warn about virtualized environments and machine-performance sensitivity.
  - Cleanup logic aggressively kills namespace-contained `iperf3`/shell loops and treats undeletable survivors as evidence of an in-progress lockup.
  - Because success is “no panic/lockup during interval,” it is a probabilistic stress test, not a deterministic correctness proof.

## `sources/bpf-next/tools/testing/selftests/net/ipvtap_test.sh`
- Purpose: concurrency-oriented shell test for `ipvtap` address management, trying to surface duplicate IP assignment conflicts across many namespaces.
- Important symbols/configuration:
  - Environment: one host namespace, one peer namespace, and `NS_COUNT=32` test namespaces each with an `ipvtap` device linked to the host-side veth.
  - `test_ip_set_thread()` repeatedly adds/removes random IPv4 and IPv6 addresses on `ipvlan0`.
  - `test_ip_set()` runs one background mutation thread per namespace under `timeout`, then scans all resulting addresses for duplicates.
- Dependencies/integration:
  - Sources `lib.sh`; uses `tests_run`, `require_command`, `log_test`, and namespace helpers.
- Risks/notes:
  - The stress pattern intentionally creates race opportunities by mixing random add/remove operations rather than replaying deterministic sequences.
  - Namespace variable indirection (`${!ns}`) makes the script slightly hard to follow.
  - Validation only checks final steady-state uniqueness, not transient misbehavior.

## `sources/bpf-next/tools/testing/selftests/net/l2_tos_ttl_inherit.sh`
- Purpose: matrix test for whether L2-carrying tunnels (`gretap`, `vxlan`, `geneve`, over IPv4 or IPv6) correctly inherit or fix outer TOS/TTL from inner payload traffic.
- Important symbols/configuration:
  - Parameters under test: tunnel `type`, outer IP version, inner payload type (`4`, `6`, `other`/ARP), `tos_ttl` mode (`inherit` or random fixed), and optional VLAN-on-top.
  - `setup()` builds two namespaces, configures the selected tunnel type, sets random expected TOS/TTL, optionally adds VLAN interfaces, and assigns inner addresses.
  - `verify()` runs `ping`, captures one outer packet with `tcpdump`, and extracts `tos`/`ttl` or `class`/`hlim` fields for comparison.
- Dependencies/integration:
  - Requires root and `tcpdump`; no `lib.sh`.
  - Dynamically `modprobe`s `gre`, `vxlan`, `geneve` and skips unavailable types by not entering their loops.
- Risks/notes:
  - Packet filters and byte offsets are heavily hand-computed per tunnel/outer/inner/VLAN combination; maintenance risk is high.
  - For ARP inner traffic under inherit mode, the expected values are reset to `0x00` / `64`, encoding the expectation that non-IP payload cannot contribute inheritable values.
  - Good study target for practical encapsulation offset reasoning and tunnel-device CLI syntax.

## `sources/bpf-next/tools/testing/selftests/net/l2tp.sh`
- Purpose: end-to-end L2TPv3 over IPv4 and IPv6 between two hosts through a router namespace, including optional IPsec transport protection around the outer path.
- Important symbols/configuration:
  - Topology: `host_1`, `router`, `host_2` with loopback identities and routed underlay links.
  - L2TP setup functions: `setup_l2tp_ipv4()` and `setup_l2tp_ipv6()` create tunnels/sessions and add routes toward peer loopback addresses.
  - IPsec setup: `setup_ipsec()` programs symmetric transport-mode ESP policies/states for both IPv4 and IPv6 underlays using AES-GCM.
  - Test execution: `run_ping()` checks base tunnel address reachability and routed loopback reachability for both IPv4 and IPv6; `run_tests()` runs before IPsec, with IPsec, and after teardown.
- Dependencies/integration:
  - Sources `lib.sh`; uses `setup_ns`, `cleanup_ns`, kselftest status vars.
  - Depends on `ip l2tp`, `ip xfrm`, and `ping`/`ping6`.
- Risks/notes:
  - Uses command wrappers (`run_cmd`) for logging but not strict shell `set -e` during test execution, so pass/fail accounting relies on explicit return checks.
  - IPsec coverage is transport-mode only and uses a fixed static key.
  - Good study example for layering: routed underlay, L2TP tunnel device, loopback-reachability overlay, then optional XFRM around the underlay.
