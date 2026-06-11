## `sources/bpf-next/tools/testing/selftests/net/busy_poller.c`
- Purpose: standalone selftest helper that configures per-NAPI settings through YNL, then runs a TCP listener using epoll busy-poll ioctls and writes received payloads to an output file.
- Important symbols: `cfg_*` globals hold CLI state; the local `epoll_params` fallback and `EPIOCSPARAMS`/`EPIOCGPARAMS` compat block hide libc header lag; `parse_opts()` validates integer ranges; `setup_queue()` fetches a NAPI id for `cfg_ifindex` and applies defer/GRO/IRQ/threaded settings; `run_poller()` creates the socket, programs epoll busy-poll params, accepts one connection, and drains reads into `write_chunk()`.
- Dependencies/integration: depends on generated YNL netdev bindings via `ynl.h` and `"netdev-user.h"`, kernel epoll busy-poll ioctl support, and a caller that passes an interface index plus output path. This is clearly meant to support higher-level net selftests rather than be a general tool.
- Risks/study notes: `setup_queue()` assumes the first returned NAPI object is the right one; `bind()` calls `error(0, ...)` and does not exit on failure; the output file is opened without `O_TRUNC`; the event loop treats any nonpositive `read()` as loop termination, so `EAGAIN` and EOF are not distinguished.

## `sources/bpf-next/tools/testing/selftests/net/can/Makefile`
- Purpose: kselftest build glue for the CAN raw-filter test.
- Important configuration: `CFLAGS` adds warnings, debug info, kernel UAPI headers from `$(top_srcdir)/usr/include`, and `$(KHDR_INCLUDES)`; `TEST_PROGS := test_raw_filter.sh`; `TEST_GEN_FILES := test_raw_filter`.
- Dependencies/integration: includes `../../lib.mk`, so build/run behavior is driven by the shared kselftest framework.
- Risks/study notes: minimal file; the main thing to notice is that the shell wrapper is the runnable test, while `test_raw_filter` is a generated helper binary.

## `sources/bpf-next/tools/testing/selftests/net/can/test_raw_filter.c`
- Purpose: kselftest-harness fixture validating raw CAN filter semantics for combinations of base ID, `CAN_EFF_FLAG`, and `CAN_RTR_FLAG`.
- Important symbols: `send_can_frames()` emits four frames for one logical testcase; `FIXTURE(can_filters)` owns the CAN RAW socket; `FIXTURE_VARIANT_ADD(...)` enumerates expected receive sets; `TEST_F(can_filters, test_filter)` installs one `struct can_filter`, sends traffic, then verifies exact receive count, ID, testcase marker byte, and flag set.
- Dependencies/integration: depends on a live CAN interface named by `CANIF`, Linux CAN UAPI headers, and `kselftest_harness.h`. The paired shell script creates or configures the interface before execution.
- Risks/study notes: the test enables `CAN_RAW_RECV_OWN_MSGS`, so it is explicitly validating looped-back self-traffic; expectations are exhaustive and table-driven, which makes this file a good reference for raw filter flag semantics.

## `sources/bpf-next/tools/testing/selftests/net/can/test_raw_filter.sh`
- Purpose: environment/setup wrapper for `test_raw_filter`.
- Important symbols/configuration: defaults `CANIF` to `vcan0` and `BITRATE` to `500000`; `setup()` creates `vcan` or configures a physical CAN device, brings it up, and `cleanup()` tears it down.
- Dependencies/integration: sources `../lib.sh`, runs the generated `./test_raw_filter`, and reports through `check_err`/`log_test`/`tests_run`.
- Risks/study notes: strongly depends on `ip link` support for CAN/vcan and on permission to create interfaces; this wrapper is the reason the C test can assume `CANIF` already exists.

## `sources/bpf-next/tools/testing/selftests/net/cmsg_ip.sh`
- Purpose: script suite for per-packet IP/IPv6 control-message behavior, primarily exercising `cmsg_sender`.
- Important symbols/configuration: namespace/dummy-link setup, `check_result()`, `test_dscp()`, and `test_ttl_hoplimit()`; loops cover override mode (`setsock`, `cmsg`, `both`, `diff`), protocol kind (`u/U/i/r`), and IPv4/IPv6 option families such as DONTFRAG, TOS/TCLASS, TTL/HOPLIMIT, and basic IPv6 extension headers.
- Dependencies/integration: requires `lib.sh`, `tcpdump --immediate-mode`, `ip netns`, and the local `./cmsg_sender` binary. Packet-field verification is done by reading a temp pcap back through `tcpdump -r`.
- Risks/study notes: timing-sensitive (`sleep 0.05`, loop until background `tcpdump` exits); test outcomes depend on exact `cmsg_sender` exit codes; the final IPv6 exthdr loop logs `$prot` without reassigning it in that scope, so result labels may be stale.

## `sources/bpf-next/tools/testing/selftests/net/cmsg_sender.c`
- Purpose: reusable packet sender for cmsg/socket-option selftests; it can send UDP, ICMP, or raw traffic with per-send ancillary data and optionally read TX timestamping results.
- Important symbols: `struct options opt` captures all CLI state; `cs_parse_args()` maps flags to socket family/protocol, setsockopt fields, cmsg fields, `SO_TXTIME`, and timestamping; `cs_write_cmsg()` serializes ancillary data; `ca_set_sockopts()` applies persistent socket options; `cs_read_cmsg()` drains `MSG_ERRQUEUE` timestamping and prints relative times.
- Dependencies/integration: used by multiple shell tests in this subset; depends on Linux socket APIs for `SO_MARK`, `SO_PRIORITY`, IPv4 TOS/TTL, IPv6 DONTFRAG/TCLASS/HOPLIMIT, `SCM_TXTIME`, and TX timestamping.
- Risks/study notes: argument parsing uses `atoi()` with little range checking; `getaddrinfo()` and `socket()` error codes are assigned to the opposite enum names (`ERN_SOCK_CREATE` vs `ERN_RESOLVE`); raw-socket setup writes the transport header into the payload buffer and manually sets the destination port/protocol; timestamp reading only runs when `-t` is enabled and assumes Linux error-queue layout.

## `sources/bpf-next/tools/testing/selftests/net/cmsg_so_mark.sh`
- Purpose: validates that `SO_MARK` set via setsockopt or cmsg changes routing outcome.
- Important symbols/configuration: namespace with dummy link and policy rules sending `fwmark $MARK` traffic to prohibit table 300; loop matrix over IPv4/IPv6, protocol (`u/i/r`), and override source (`-M` setsockopt, `-m` cmsg, or both).
- Dependencies/integration: depends entirely on `./cmsg_sender` returning `0` for allowed sends and `1` for rejected sends, plus `lib.sh` namespace helpers.
- Risks/study notes: the script only iterates `setsock cmsg both`, but still contains a dead `diff` branch; that suggests the matrix was simplified without cleaning all branches.

## `sources/bpf-next/tools/testing/selftests/net/cmsg_so_priority.sh`
- Purpose: validates `SO_PRIORITY` via both cmsg (`-Q`) and setsockopt (`-P`) by observing VLAN priority mapping on egress.
- Important symbols/configuration: `create_filter()` installs `tc flower` matches on `dummy1` egress using VLAN priority and destination IP; a VLAN subinterface with `egress-qos-map 0:0 ... 7:7` converts socket priority into observable VLAN PCP.
- Dependencies/integration: requires `jq`, `tc -j -s`, `ip netns`, and `./cmsg_sender`; packet delivery is checked by reading per-filter packet counters from JSON.
- Risks/study notes: assumes `tc` JSON schema and handle selection remain stable; raw traffic uses separate target IPs (`TGT*_RAW`) because the matching path differs; failures are counter-based rather than payload-based.

## `sources/bpf-next/tools/testing/selftests/net/cmsg_time.sh`
- Purpose: checks TX timestamping and `SO_TXTIME` behavior exposed by `cmsg_sender`.
- Important symbols/configuration: dummy namespace, `fq` qdisc requirement, and `check_result()` with optional `xfail` handling; test matrix spans IPv4/IPv6 and UDP/ICMP/RAW protocols.
- Dependencies/integration: consumes textual output from `./cmsg_sender -t` and uses `wc`, `sed`, and `awk` to assert timestamp count, presence of `SCHED`/`SND`, and relative delay.
- Risks/study notes: heavily timing-dependent; the “relative” TXTIME check is explicitly allowed to xfail on slow machines via `KSFT_MACHINE_SLOW`.

## `sources/bpf-next/tools/testing/selftests/net/double_udp_encap.sh`
- Purpose: end-to-end regression suite for double UDP encapsulation over VXLAN/Geneve, covering segmentation, aggregation, GRO hints, checksum modes, and inner-protocol inheritance.
- Important symbols: `create_gnv_endpoint()` uses the YNL Python CLI to create Geneve devices; `create_vxlan_endpoint()` builds VXLAN devices through `ip link`; `create_ns*()` assemble nested tunnels; `run_test()` uses `udpgso_bench_tx/rx`, iptables counters, and a compiled BPF filter to count wire packets versus logical payload packets.
- Dependencies/integration: depends on `lib.sh`, `pyynl` CLI, `udpgso_bench_tx`, `udpgso_bench_rx`, `nfbpf_compile`, `jq`, `ethtool`, iptables/ip6tables, and namespace support. It is tightly coupled to kernel tunnel offload/GSO/GRO behavior.
- Risks/study notes: the BPF filter uses fixed header offsets, so it is brittle by design; offload toggles and GRO behavior are environment-sensitive; several scenarios exist specifically to verify when GRO should not coalesce.

## `sources/bpf-next/tools/testing/selftests/net/drop_monitor_tests.sh`
- Purpose: validates software and hardware drop-monitor capture paths.
- Important symbols/configuration: `setup()` loads `netdevsim`, creates a dummy device in a namespace, creates a `netdevsim` instance, and brings its netdev up; `sw_drops_test()` installs a dropping `tc flower` rule and uses `mausezahn` plus `dwdump`; `hw_drops_test()` flips a `devlink` trap between `trap` and `drop`.
- Dependencies/integration: requires root and many external tools (`ip`, `devlink`, `tshark`, `dwdump`, `udevadm`, `timeout`, `mausezahn`), plus a recent enough `tshark` dissector for `net_dm`.
- Risks/study notes: very environment-heavy and sensitive to tool/kernel availability; packet assertions are based on offline pcap inspection, not direct API calls.

## `sources/bpf-next/tools/testing/selftests/net/epoll_busy_poll.c`
- Purpose: kselftest-harness validation of epoll busy-poll ioctls and parameter semantics.
- Important symbols: compatibility `epoll_params` block; `FIXTURE(invalid_fd)` checks `ENOTTY` on non-epoll FDs; `FIXTURE(epoll_busy_poll)` owns the epoll FD and process capabilities; tests cover default reads, invalid writes, valid write/readback, permission gating for oversized budgets, and invalid ioctl numbers.
- Dependencies/integration: depends on `kselftest_harness.h`, `libcap`, and kernel support for `EPIOCSPARAMS`/`EPIOCGPARAMS`.
- Risks/study notes: capability tests deliberately mutate the process effective `CAP_NET_ADMIN` set mid-test; invalid-pointer probes use a hardcoded bogus address; this file is narrower than `busy_poller.c` and only verifies ioctl API behavior, not actual packet polling.

## `sources/bpf-next/tools/testing/selftests/net/fcnal-ipv4.sh`
- Purpose: thin launcher for the IPv4 subset of the larger functional routing/VRF suite.
- Important symbols/configuration: simply runs `./fcnal-test.sh -t ipv4`.
- Dependencies/integration: exists so the big suite can be split into groupable test entry points.
- Risks/study notes: behavior is entirely delegated to `fcnal-test.sh`.

## `sources/bpf-next/tools/testing/selftests/net/fcnal-ipv6.sh`
- Purpose: thin launcher for the IPv6 subset of the larger functional routing/VRF suite.
- Important symbols/configuration: runs `./fcnal-test.sh -t ipv6`.
- Dependencies/integration: same role as the IPv4 wrapper.
- Risks/study notes: no standalone logic.

## `sources/bpf-next/tools/testing/selftests/net/fcnal-other.sh`
- Purpose: thin launcher for the “other/use_cases” subset of the larger functional suite.
- Important symbols/configuration: runs `./fcnal-test.sh -t other`.
- Dependencies/integration: used to isolate non-basic use-case coverage.
- Risks/study notes: no standalone logic.

## `sources/bpf-next/tools/testing/selftests/net/fcnal-test.sh`
- Purpose: large functional networking suite covering IPv4/IPv6 ping, TCP, UDP, address binding, runtime deletion, netfilter interactions, VRF behavior, and a few composed use cases.
- Important symbols/configuration: extensive global topology config (`NSA/NSB/NSC`, `VRF`, address plans, MD5 passwords); setup/teardown primitives `create_vrf()`, `create_ns()`, `connect_ns()`, `setup()`, `setup_lla_only()`, `cleanup()`; command wrappers `run_cmd*()` and reporting helpers `log_test*()`; dispatch groups `TESTS_IPV4`, `TESTS_IPV6`, `TESTS_OTHER`.
- Dependencies/integration: depends on `lib.sh`, a generated `nettest` binary, ping/ping6, iptables/ip6tables, VRF support, namespace support, sysctl knobs, and optional bridge/netfilter modules. The three wrapper scripts select subsets through `-t`.
- Risks/study notes: this is stateful and timing-heavy; many tests intentionally document odd kernel behavior rather than ideal behavior; there are many kernel-version-sensitive sysctls and comments noting cases that “should fail” but do not; this file is the central behavioral reference in the subset.

## `sources/bpf-next/tools/testing/selftests/net/fdb_flush.sh`
- Purpose: exercises `bridge fdb flush` filtering for VXLAN and bridge devices across device, VNI, src VNI, port, dst IP, nexthop ID, entry state, flags, combined arguments, and remote-attribute matching.
- Important symbols: `MAC_POOL_1/2`, `fdb_add_mac_pool_*()`, `fdb_check_n_entries_by_dev_filter()`, the `vxlan_test_flush_by_*` family, `bridge_test_flush_by_*`, and `bridge_vxlan_test_flush()`; `setup()` creates two VXLAN devices and two bridges inside a namespace.
- Dependencies/integration: depends on root, `bridge`/`ip` tooling with VXLAN flush support, `lib.sh`, and kernel support for remote-attribute flush paths.
- Risks/study notes: verification is string/grep-based over `bridge fdb show`, so output-format changes would hurt; some tests rebuild `vx10` in `external` mode to expose `src_vni`; `bridge_vxlan_test_flush()` explicitly expects a mixed bridge/VXLAN operation to partially fail while still flushing bridge entries.

## `sources/bpf-next/tools/testing/selftests/net/fdb_notify.sh`
- Purpose: ensures FDB add/delete operations generate a single notification, not duplicates.
- Important symbols/configuration: `do_test_dup()` runs `bridge monitor fdb`, performs one `bridge fdb add/del`, then counts matching lines in a temp file; individual tests cover bridge, VXLAN (`self`/`master`), and macvlan (`self`/`master`) cases.
- Dependencies/integration: relies on `lib.sh` helpers such as `defer`, `defer_scope_*`, `adf_ip_link_add`, and the shared kselftest shell harness state (`tests_run`, `EXIT_STATUS`).
- Risks/study notes: notification detection is timing-based with sleeps; correctness depends on monitor output containing exactly one matching line for the MAC under test.

## `sources/bpf-next/tools/testing/selftests/net/fib-onlink-tests.sh`
- Purpose: validates `ip route ... onlink` acceptance and rejection rules for IPv4 and IPv6, including default table, VRF table, and multipath cases.
- Important symbols/configuration: associative arrays define interface names, addresses, test prefixes, connected/recursive gateways, and mapped addresses; `setup()` builds the namespace topology and VRF; `run_ip*()` helpers try route adds and compare return codes; `valid_onlink_*()` and `invalid_onlink_*()` encode the matrix.
- Dependencies/integration: depends on `lib.sh`, `ip` with VRF support, namespaces, and route/nexthop validation in the kernel.
- Risks/study notes: assertions are entirely command-return-code based; the array declaration `declare -A TEST_NET4IN6IN6` does not match later `TEST_NET4IN6[...]` use, which looks like a typo worth checking if behavior diverges.

## `sources/bpf-next/tools/testing/selftests/net/fib_nexthop_multiprefix.sh`
- Purpose: regression test for cached route exceptions in shared `fib_nh` / `fib6_nh` nexthops used by multiple prefixes, especially PMTU exceptions per remote host.
- Important symbols/configuration: topology `h0-r1-h1/h2/h3`; `setup()` creates namespaces, addresses, and shared nexthop IDs `4` and `6`; `change_mtu()` manipulates path MTU; `validate_v4_exception()` and `validate_v6_exception()` probe `route get` output for cached MTU.
- Dependencies/integration: depends on `lib.sh`, `taskset`, ping/ping6, namespace routing, and kernel route-cache exception reporting.
- Risks/study notes: the test is output-format-sensitive (`ip route get` greps for `cache .* mtu`); it pre-populates cached routes per CPU, so CPU topology and scheduler behavior matter; this is specifically about exception isolation across multiple destinations sharing one nexthop object.

## `sources/bpf-next/tools/testing/selftests/net/fib_nexthop_nongw.sh`
- Purpose: minimal regression test for a nexthop object that specifies only an egress device, not a gateway.
- Important symbols/configuration: `setup()` creates two namespaces, a dummy `eth0` with source address in `h1`, a veth pair to `h2`, then installs `nexthop id 1 dev veth0` and a route using `nhid 1`; main validates `route get` and `ping`.
- Dependencies/integration: depends on `lib.sh`, namespace support, and kernel nexthop-object routing.
- Risks/study notes: the test scope is intentionally narrow; it checks that route lookup and actual forwarding both work, but does not inspect source-address choice beyond “ping succeeds.”
