## `sources/bpf-next/tools/testing/selftests/net/traceroute.sh`
- Purpose: shell selftest driver for IPv4/IPv6 `traceroute` and `traceroute6`, including VRF and RFC 5837 ICMP extension cases.
- Important symbols/config: `run_cmd`, version gates `check_traceroute*_version`, topology builders `create_ns`/`connect_ns`, per-scenario `setup_*`/`run_*`; requires `traceroute`, `traceroute6`, `jq`.
- Dependencies/integration: sources `lib.sh` for namespace lifecycle and result logging; uses `ip netns`, `sysctl`, bridges, VRFs, and sysctls like `net.ipv[46].icmp*_extension_mask`.
- Risks/study notes: output matching is grep-based and version-sensitive; version parsing is simplistic; tests rely on hardcoded addresses/topologies and on precise traceroute text formatting.

## `sources/bpf-next/tools/testing/selftests/net/tun.c`
- Purpose: C kselftest for TUN/TAP queue lifecycle and virtio-net UDP tunnel GSO/GRO behavior over Geneve.
- Important symbols/config: `tun_alloc/open/attach/detach/delete`, `geneve_create`, `udp_socket_open`, `build_gso_packet_into_tun`, `parse_udp_tunnel_vnet_packet`; fixtures `tun` and `tun_vnet_udptnl`; large `TUN_VNET_UDPTNL_VARIANT_ADD` matrix covers 4in4/6in4/4in6/6in6 and edge sizes.
- Dependencies/integration: uses `kselftest_harness.h`, `tuntap_helpers.h`, `/dev/net/tun`, socket ioctls, YNL-backed netlink helpers, Geneve device creation, and virtio tunnel headers.
- Risks/study notes: packet parser assumes fixed Geneve header/no options; string copies into `ifr_name` rely on bounded caller buffers; XFAIL entries document known failing size cases and are part of expected behavior.

## `sources/bpf-next/tools/testing/selftests/net/tuntap_helpers.h`
- Purpose: shared inline helper layer for tuntap selftests, covering YNL netlink ops and packet/header construction.
- Important symbols/config: `ip_addr_add`, `ip_neigh_add`, `ip_route_get`, `ip_link_add/del`; packet builders `build_eth`, `build_ipv4_header`, `build_ipv6_header`, `build_geneve_header`, `build_udp_packet`, `build_virtio_net_hdr_v1_hash_tunnel`.
- Dependencies/integration: pulls in generated YNL headers (`rt-route-user.h`, `rt-addr-user.h`, `rt-neigh-user.h`, `rt-link-user.h`) plus `ynl.h`; consumed directly by `tun.c`.
- Risks/study notes: checksum logic assumes simple headers and pseudoheader layout; Geneve support is minimal fixed 8-byte header; external `if_nametoindex()` is declared but defined elsewhere/toolchain-provided.

## `sources/bpf-next/tools/testing/selftests/net/txring_overwrite.c`
- Purpose: regression test for PF_PACKET `PACKET_TX_RING`, verifying consecutive sends from the same ring slot preserve original packet contents.
- Important symbols/config: `build_packet`, `setup_rx`, `setup_tx`, `send_pkt`, `read_verify_pkt`; uses one-page single-frame TX ring on loopback.
- Dependencies/integration: raw packet sockets, `TPACKET_HDRLEN`, `PACKET_TX_RING`, loopback ifindex lookup.
- Risks/study notes: verification is tightly coupled to current packet layout (`buf[60]` expected payload byte) and fixed 100-byte receive length; this is a narrow regression check, not a general ring validator.

## `sources/bpf-next/tools/testing/selftests/net/txtimestamp.c`
- Purpose: command-line test program for transmit timestamping on TCP/UDP/RAW/PF_PACKET over IPv4/IPv6, validating SCHED/SND/ACK timing and keys.
- Important symbols/config: many global `cfg_*` knobs; `do_test`, `recv_errmsg`, `__recv_errmsg_cmsg`, `print_timestamp`, `validate_key`, `validate_timestamp`; supports cmsg-based timestamp requests and `SCM_TS_OPT_ID`.
- Dependencies/integration: errqueue (`MSG_ERRQUEUE`), `SO_TIMESTAMPING`, poll/epoll, raw header construction, optional listener mode used by `txtimestamp.sh`.
- Risks/study notes: heavy global state and text output parsing assumptions; option parser has surprising `case 'E'` fallthrough into `'F'`; raw/PF_PACKET modes manually craft headers and checksum fields.

## `sources/bpf-next/tools/testing/selftests/net/txtimestamp.sh`
- Purpose: shell wrapper that shapes loopback timing with `netem`/IFB and runs `txtimestamp` across protocol and API combinations.
- Important symbols/config: `setup`, `run_test_v4v6`, `run_test_tcpudpraw`, `run_test_all`; hardcodes `-v 10000 -V 60000 -t 8000 -S 80000`.
- Dependencies/integration: `tc`, `modprobe ifb`, `ip`, `./txtimestamp`, and `./in_netns.sh` to isolate qdisc changes.
- Risks/study notes: no explicit teardown here, so correctness depends on netns wrapper isolation; the delay model is encoded in comments and constants, so any qdisc behavior change can invalidate expectations.

## `sources/bpf-next/tools/testing/selftests/net/udpgro.sh`
- Purpose: functional shell tests for UDP GRO/GSO receive behavior, including plain GRO, NAT corner cases, and multiple receiving sockets.
- Important symbols/config: `cfg_veth`, `run_one`, `run_one_nat`, `run_one_2sock`, `run_test`, `run_nat_test`, `run_2sock_test`.
- Dependencies/integration: `lib.sh`, `udpgso_bench_rx`, `udpgso_bench_tx`, `iptables`/`ip6tables`, `ethtool`, `in_netns.sh`.
- Risks/study notes: sender/receiver arg splitting via literal `rx` separator is brittle; test success depends on port-listen synchronization and iptables NAT behavior.

## `sources/bpf-next/tools/testing/selftests/net/udpgro_bench.sh`
- Purpose: benchmark wrapper for UDP/TCP over veth with XDP attached, comparing plain GSO and GRO-enabled receive paths.
- Important symbols/config: `BPF_FILE=lib/xdp_dummy.bpf.o`, `run_one`, `run_udp`, `run_tcp`, `run_all`.
- Dependencies/integration: `udpgso_bench_rx`, `udpgso_bench_tx`, peer netns veth setup, XDP attach via `ip link set ... xdp`.
- Risks/study notes: `run_all`’s IPv6 TCP branch mistakenly reuses `ipv4_args`; receiver args inherit `-4` by substring match on TX args, so family propagation is implicit.

## `sources/bpf-next/tools/testing/selftests/net/udpgro_frglist.sh`
- Purpose: GRO fraglist benchmark variant using XDP plus tc BPF NAT translation helpers.
- Important symbols/config: enables `rx-gro-list`, attaches `nat6to4.bpf.o` tc filters, then runs `udpgso_bench_rx`/`tx`.
- Dependencies/integration: `xdp_dummy.bpf.o`, `nat6to4.bpf.o`, `tc` clsact/BPF, peer netns veth topology.
- Risks/study notes: contains obvious debug leftovers (`echo` lines), odd duplicated `-t` in `run_tcp`, and hardwired receiver-side `-4`; this script looks more experimental than polished.

## `sources/bpf-next/tools/testing/selftests/net/udpgro_fwd.sh`
- Purpose: end-to-end GRO forwarding and fraglist tests across namespaces, including bare UDP, NAT workarounds, VXLAN overlay, checksum validation, and perf runs.
- Important symbols/config: `create_ns`, `create_vxlan_pair`, `run_test`, `run_test_csum`, `run_bench`; uses counter-based expectations on `iptables`/`ip6tables`.
- Dependencies/integration: `lib.sh`, `xdp_dummy.bpf.o`, `udpgso_bench_rx/tx`, `iperf3`, `jq`, `ethtool`, VXLAN devices, bridges.
- Risks/study notes: packet-count checks allow noise tolerance; topology mutates MTUs/offloads/bridges extensively; string-built commands like `$ipt"-save"` rely on shell concatenation and are easy to misread.

## `sources/bpf-next/tools/testing/selftests/net/udpgso.c`
- Purpose: regression matrix for `UDP_SEGMENT` behavior over IPv4/IPv6, covering success/failure boundaries, connected vs connectionless mode, msg_more, and optional setsockopt API.
- Important symbols/config: `testcases_v4`, `testcases_v6`, `send_one`, `run_one`, `run_all`, `run_test`; constants derive MSS/max payload from MTU 1500.
- Dependencies/integration: exercised by `udpgso.sh`; uses plain UDP sockets and optional `UDP_SEGMENT` cmsg or socket option.
- Risks/study notes: if no `-4`/`-6` options are passed, no tests run yet program still prints `OK`; expectations are tightly tied to local MTU assumptions and local receive semantics.

## `sources/bpf-next/tools/testing/selftests/net/udpgso.sh`
- Purpose: shell harness that prepares loopback or dummy-device MTU/offload configurations and invokes `udpgso` in isolated namespaces.
- Important symbols/config: `test_dev_mtu`, `test_route_mtu`, `test_hw_gso_hw_csum`, `test_sw_gso_hw_csum`, `test_sw_gso_sw_csum`; main body runs IPv4/IPv6 cmsg, setsockopt, connected, msg_more, and no-recv offload cases.
- Dependencies/integration: `ip`, `ethtool`, `in_netns.sh`, `./udpgso`.
- Risks/study notes: special internal invocation mode expects `test_* -- cmd`; brittle if called differently, but controlled by the script itself.

## `sources/bpf-next/tools/testing/selftests/net/udpgso_bench.sh`
- Purpose: kselftest-style benchmark/test wrapper for `udpgso_bench_rx` and `udpgso_bench_tx` on loopback.
- Important symbols/config: pass/skip/fail accounting helpers, `run_one`, `run_udp`, `run_tcp`, `run_all`; covers sendmmsg, GSO, zerocopy, timestamps, and audits.
- Dependencies/integration: `ss` for readiness, `in_netns.sh` for isolation, bench binaries as subprocesses.
- Risks/study notes: readiness detection is string-match based on `ss` output; TCP zerocopy audit is commented out as intermittently failing, which signals known instability.

## `sources/bpf-next/tools/testing/selftests/net/udpgso_bench_rx.c`
- Purpose: configurable benchmark receiver for UDP/TCP, optionally validating UDP payload patterns and GRO segment cmsg delivery.
- Important symbols/config: `parse_opts`, `do_socket`, `do_flush_udp`, `do_flush_tcp`, `recv_msg`; options govern expected packet count/len/GSO size and whether to enable `UDP_GRO`.
- Dependencies/integration: paired with `udpgso_bench_tx.c`, used by multiple shell harnesses.
- Risks/study notes: default family is IPv6 unless `-4`; UDP drain loop uses fixed `budget=256` per poll cycle; TCP verify mode is explicitly unimplemented.

## `sources/bpf-next/tools/testing/selftests/net/udpgso_bench_tx.c`
- Purpose: high-rate sender/benchmark generator for TCP/UDP, plain sends, sendmmsg, UDP GSO, tx timestamps, and zerocopy.
- Important symbols/config: `send_tcp`, `send_udp`, `send_udp_sendmmsg`, `send_udp_segment`, errqueue handling via `flush_errqueue*`; audit counters `stat_tx_ts`, `stat_zcopies`.
- Dependencies/integration: used by all UDP GRO/GSO shell scripts; depends on `kselftest.h` for skip codes and Linux errqueue APIs.
- Risks/study notes: many option combinations are mutually constrained in `parse_opts`; audit accuracy depends on errqueue draining before timeout; throughput output mixes per-second and final aggregated reporting.

## `sources/bpf-next/tools/testing/selftests/net/unicast_extensions.sh`
- Purpose: selftests for Linux handling of unconventional IPv4 unicast ranges, including reserved ranges and addresses expected to remain invalid.
- Important symbols/config: `_do_segmenttest`, `_do_route_test`, `segmenttest`, `route_test`; `expect_failure` flips expected outcomes for forbidden cases.
- Dependencies/integration: `lib.sh`, generated `nettest`, `ip`, `ping`, `timeout`.
- Risks/study notes: comments explicitly encode current kernel policy expectations; helper redirections suppress most output, so debugging failing cases requires re-running with manual visibility.

## `sources/bpf-next/tools/testing/selftests/net/veth.sh`
- Purpose: selftests for veth feature flags, GRO/TSO aggregation behavior, channel configuration, XDP interactions, and optional stress.
- Important symbols/config: `chk_gro_flag`, `chk_tso_flag`, `chk_channels`, `chk_gro`, `do_stress`; uses temp `nstat` history file to count receive aggregation.
- Dependencies/integration: `xdp_dummy.bpf.o`, `ethtool`, `nstat`, `udpgso_bench_rx/tx`, network namespaces.
- Risks/study notes: many tests are timing-sensitive and stateful; stress mode is intentionally aggressive and CPU-count dependent; success often hinges on offload semantics rather than packet contents.

## `sources/bpf-next/tools/testing/selftests/net/vlan_bridge_binding.sh`
- Purpose: operstate selftest for VLAN upper devices on a bridge with `bridge_binding` on/off and toggled under different link-down states.
- Important symbols/config: `setup_prepare`, `add_vlans`, `set_vlans`, `do_test_binding`, `do_test_binding_on/off`, individual toggle tests.
- Dependencies/integration: `lib.sh` advanced helpers (`adf_*`, `busywait`, `defer_scope_*`), `jq` for operstate inspection.
- Risks/study notes: expected-state matrices are positional and terse; correctness depends on async operstate settling and helper semantics not visible here.

## `sources/bpf-next/tools/testing/selftests/net/vlan_hw_filter.sh`
- Purpose: crash/regression checks around VLAN ID 0 and `rx-vlan-filter` with a bond device inside a netns.
- Important symbols/config: tests `test_vlan_filter_check`, `test_vlan0_del_crash_01/02/03`, `test_vid0_memleak`; simple `fail` and per-test `setup`/`cleanup`.
- Dependencies/integration: `ip`, `ethtool`, bond/veth support.
- Risks/study notes: these are mostly “did not crash” validations with generic error text; they do not deeply inspect state after operations.

## `sources/bpf-next/tools/testing/selftests/net/vrf-xfrm-tests.sh`
- Purpose: tests combinations of VRF, XFRM policies/states, XFRM devices, and optional qdisc on the VRF device.
- Important symbols/config: topology helpers `create_vrf`, `create_ns`, `connect_ns`; `setup_xfrm`, `setup_xfrm_dev`, `run_tests`; hardcoded ESP auth/encryption keys and SPIs.
- Dependencies/integration: `lib.sh`, `ip xfrm`, `ping`/`ping6`, `tc`, VRF and XFRM kernel support.
- Risks/study notes: known failing selector cases are commented out rather than marked expected-fail; result counters rely on shell arithmetic with initially empty vars.

## `sources/bpf-next/tools/testing/selftests/net/vrf_route_leaking.sh`
- Purpose: verifies ICMP error routing, traceroute hops, MTU errors, and local socket behavior across leaked routes between VRFs in symmetric and asymmetric topologies.
- Important symbols/config: `setup_sym`, `setup_asym`, `check_connectivity*`, `ipv4_*`/`ipv6_*` test functions; `DEFAULT_TTYPE=sym`.
- Dependencies/integration: `lib.sh`, `nettest`, `traceroute`/`traceroute6`, `ping`/`ping6`, VRF support.
- Risks/study notes: many assertions are grep matches against command output strings; topology setup is large and stateful, so this file is worth reading together with the comments at the top.

## `sources/bpf-next/tools/testing/selftests/net/vrf_strict_mode_test.sh`
- Purpose: exercises the per-netns `net.vrf.strict_mode` sysctl and table-ID uniqueness rules for VRF devices.
- Important symbols/config: `read_strict_mode`, `enable/disable_strict_mode*`, `add_vrf*_check`, `vrf_strict_mode_tests_init/testns/mix`.
- Dependencies/integration: `lib.sh`, `ip`, `modprobe vrf`, `/proc/sys/net/vrf/strict_mode`.
- Risks/study notes: expected return codes are specific (`0`, `1`, `2`) and assume current `ip` behavior; “init” is a logical alias handled by helper logic, not a literal namespace.

## `sources/bpf-next/tools/testing/selftests/net/xfrm_policy.sh`
- Purpose: deep regression test for XFRM policy lookup, overlap/merge behavior, exceptions, threshold moves, and random insertion order.
- Important symbols/config: `do_esp`, `do_overlap`, `do_exception`, `check_xfrm`, `check_exceptions`, `check_hthresh_repeat`, `check_random_order`.
- Dependencies/integration: `lib.sh`, `ip xfrm`, `iptables` policy match counters, multiple namespaces forming an IPsec tunnel path.
- Risks/study notes: randomized policy insertion and random sleeps make runs less deterministic; counter-based tunnel-use detection is clever but indirect.

## `sources/bpf-next/tools/testing/selftests/net/xfrm_policy_add_speed.sh`
- Purpose: simple performance benchmark for bulk XFRM policy insertion via `ip -batch`.
- Important symbols/config: `maxpolicies`, `do_dummies4`, `do_bench`; scales policy counts by powers of ten and verifies installed count afterward.
- Dependencies/integration: `lib.sh`, `timeout`, `ip xfrm`, one generated namespace.
- Risks/study notes: failure mode is warning-oriented and benchmark-centric; count verification is coarse and does not inspect policy correctness beyond presence.

## `sources/bpf-next/tools/testing/selftests/net/xfrm_state.sh`
- Purpose: multi-topology IPsec/XFRM test suite focused on ICMP error source behavior and PMTU handling through ESP tunnels.
- Important symbols/config: modular setup pipeline (`setup_ns_set_*`, `setup_namespaces`, `setup_network`, `setup_xfrm`, `setup_icmp*_filter`), per-case `test_*` functions, trap-based `run_test` wrapper.
- Dependencies/integration: `lib.sh`, `ip xfrm`, `nft`, `ping`, network namespaces; uses `flag icmp` in XFRM policies/states.
- Risks/study notes: complex subshell/trap flow makes cleanup/reporting subtle; result checks are based on specific ping output text and hardcoded MTU math.

## `sources/bpf-next/tools/testing/selftests/net/ynl.mk`
- Purpose: makefile fragment for selftests that need generated YNL netlink client code and `libynl.a`.
- Important symbols/config: `YNL_GENS`, `YNL_GEN_PROGS`, `YNL_GEN_FILES`, `YNL_OUTPUTS`, `YNL_SPECS`, `YNL_GENS_HASH`.
- Dependencies/integration: invokes `tools/net/ynl` build, adds include paths for generated headers, and copies `libynl.a` into `$(OUTPUT)`.
- Risks/study notes: the hash file trick only tracks the contents of `YNL_GENS`; broader generator/library changes are caught through normal prerequisites, not the hash.

## `sources/bpf-next/tools/testing/selftests/nolibc/Makefile`
- Purpose: build rules for nolibc selftests, producing both a pure nolibc static binary and a libc-linked comparison binary.
- Important symbols/config: `TEST_GEN_PROGS := nolibc-test libc-test`, nolibc-specific `CFLAGS`, conditional `LDLIBS = -lgcc`, inclusion of `../lib.mk`, `Makefile.compiler`, `Makefile.include`.
- Dependencies/integration: relies on shared selftest build framework plus a `headers` prerequisite for nolibc headers.
- Risks/study notes: nolibc binary is explicitly `-nostdlib -nostdinc -static`, so portability depends on toolchain support and the `tools/include/nolibc` headers.

## `sources/bpf-next/tools/testing/selftests/nolibc/nolibc-test-ignore-errno.c`
- Purpose: compile-only probe ensuring nolibc headers build when `NOLIBC_IGNORE_ERRNO` is defined.
- Important symbols/config: only `#define NOLIBC_IGNORE_ERRNO` before including `<stdlib.h>`.
- Dependencies/integration: part of the nolibc test source set; no runtime logic.
- Risks/study notes: valuable as a header-compatibility sentinel, but it provides zero behavioral coverage.

## `sources/bpf-next/tools/testing/selftests/nolibc/nolibc-test-linkage.c`
- Purpose: linkage/construction helper for nolibc tests, exposing an `errno` address accessor and constructor side effects.
- Important symbols/config: `linkage_test_errno_addr()`, global `linkage_test_constructor_test_value`, two `__attribute__((constructor))` functions setting bit flags.
- Dependencies/integration: consumed with the companion header by broader nolibc linkage tests.
- Risks/study notes: constructors only prove execution happened via bit accumulation; they do not assert a strict constructor order.

## `sources/bpf-next/tools/testing/selftests/nolibc/nolibc-test-linkage.h`
- Purpose: small public interface for the nolibc linkage helper translation unit.
- Important symbols/config: declaration of `linkage_test_errno_addr()` and `extern int linkage_test_constructor_test_value`.
- Dependencies/integration: included by tests that need to inspect errno linkage or constructor effects.
- Risks/study notes: minimal risk; this is just the cross-TU contract with a standard include guard.
