## `sources/bpf-next/tools/testing/selftests/net/rtnetlink.sh`
- Purpose: large bash selftest suite that drives many `ip`/`tc`/`bridge` rtnetlink paths for coverage, using a shared dummy device and optional per-test netns setup.
- Important symbols/configuration: `ALL_TESTS` defines manifest-like execution order; `run_cmd*` wrappers centralize command execution and failure accounting via global `ret`; helpers like `kci_add_dummy`, `kci_test_netconf`, `end_test`, `check_err`, `check_fail` implement a lightweight harness; many tests gate on tool support with `run_cmd_grep` or module presence.
- Dependencies/integration: sources `lib.sh`, requires root, `ip`, `tc`, `jq`, and often kernel modules/features such as `fou`, `netdevsim`, `macsec`, `vrf`, `bond`, `team`; used as an umbrella regression script for rtnetlink-related call paths.
- Risks/study notes: heavily stateful and side-effectful (`sysctl`, `modprobe`, `debugfs`, netns creation, background jobs); some commands intentionally bypass wrappers, so failures may be less visible; cleanup is uneven in a few paths and relies on successful sequencing, making this script sensitive to environment drift and partial test failures.

## `sources/bpf-next/tools/testing/selftests/net/rtnetlink_notification.sh`
- Purpose: validates rtnetlink multicast and anycast address notification streams by running `ip monitor` and counting emitted events when a dummy device is created/configured/deleted.
- Important symbols/configuration: `ALL_TESTS` limits scope to `kci_test_mcast_addr_notification` and `kci_test_anycast_addr_notification`; each test uses `mktemp`, background monitor PIDs, `defer`, `kill_process`, `log_test`, and compares grep match counts against fixed expectations.
- Dependencies/integration: sources `lib.sh`; needs root and `ip`; integrates with the kselftest shell harness through `tests_run`, `RET`, `EXIT_STATUS`, `ksft_skip`, `ksft_fail`.
- Risks/study notes: assertions are timing-dependent (`sleep 1`) and output-format dependent on `ip monitor`; failure modes include older iproute2 lacking subcommands and racey monitor startup/shutdown.

## `sources/bpf-next/tools/testing/selftests/net/rxtimestamp.c`
- Purpose: user-space verifier for receive-side socket timestamp APIs across raw IP, UDP, and TCP over IPv4/IPv6 loopback.
- Important symbols/configuration: `options`, `tstamps`, `socket_type`, `test_case`, and `sof_flags` model socket options and expected control messages; `test_cases[]` enumerates combinations of `SO_TIMESTAMP`, `SO_TIMESTAMPNS`, and `SO_TIMESTAMPING`; `run_test_case()` builds sockets, configures them, sends `op_size` bytes, and checks ancillary data in `do_recv()`.
- Dependencies/integration: uses libc socket APIs, Linux timestamping headers (`linux/net_tstamp.h`, `linux/errqueue.h`), and `kselftest.h` for `ARRAY_SIZE`; wrapped by `rxtimestamp.sh` to run in a network namespace.
- Risks/study notes: assumes loopback hardware timestamps are absent; uses a fixed async delay after `setsockopt(SO_TIMESTAMPING)`; raw IPv4 cases expect an extra 20-byte IP header, which is a protocol-specific ABI detail worth preserving when modifying tests.

## `sources/bpf-next/tools/testing/selftests/net/rxtimestamp.sh`
- Purpose: minimal wrapper that executes `rxtimestamp` inside `in_netns.sh`.
- Important symbols/configuration: simply forwards `"$@"` to `./rxtimestamp` under `./in_netns.sh`.
- Dependencies/integration: depends on sibling scripts/binaries being present and executable; turns the C test into an isolated selftest run.
- Risks/study notes: no local validation or setup logic; any failure surface comes from `in_netns.sh` or the binary.

## `sources/bpf-next/tools/testing/selftests/net/sample_map_ret0.bpf.c`
- Purpose: tiny XDP BPF program intended to always load while exercising control paths for map lookup verification.
- Important symbols/configuration: declares `htab` as `BPF_MAP_TYPE_HASH` and `array` as `BPF_MAP_TYPE_ARRAY`, each with `max_entries=2`; `func()` does two `bpf_map_lookup_elem()` calls and returns `1` on lookup failure, `0` otherwise.
- Dependencies/integration: uses libbpf-style BTF map definitions via `__uint`/`__type` and `SEC(".maps")`; depends on `bpf/bpf_helpers.h` and kernel BPF/XDP loader infrastructure.
- Risks/study notes: intentionally mixes key widths (`__u32 key` for hash, `__u64 key64` for array) to probe verifier/control-path behavior; not a functional packet processor, just a loader sanity sample.

## `sources/bpf-next/tools/testing/selftests/net/sample_ret0.bpf.c`
- Purpose: smallest possible XDP BPF sample that should always load and return success.
- Important symbols/configuration: local `SEC` macro and `func()` in section `"xdp"` returning constant `0`.
- Dependencies/integration: no helper or map dependencies; useful as a baseline object for loader and attach-path tests.
- Risks/study notes: deliberately trivial, so failures around this program usually indicate toolchain/loader/environment issues rather than program logic.

## `sources/bpf-next/tools/testing/selftests/net/sctp_hello.c`
- Purpose: simple SCTP client/server utility used by shell tests to establish or reject SCTP connections under specific network/VRF setups.
- Important symbols/configuration: `set_addr()` fills IPv4/IPv6 sockaddr storage; `do_client()` optionally binds a source address before `connect()` and then blocks on zero-length `recv`; server `main()` optionally uses `SO_BINDTODEVICE`, then `bind()`/`listen()`/`accept()`.
- Dependencies/integration: uses `IPPROTO_SCTP` sockets and is invoked by `sctp_vrf.sh` inside namespaces.
- Risks/study notes: error handling is minimal and stringly typed; `set_addr()` relies on pre-set `ss_family`; zero-length `recv()` is only a synchronization point, not application protocol logic.

## `sources/bpf-next/tools/testing/selftests/net/sctp_vrf.sh`
- Purpose: network-namespace SCTP regression for VRF-aware listener selection and `net.sctp.l3mdev_accept`.
- Important symbols/configuration: `setup()` builds three namespaces, two client veths, two server VRFs, shared IPv4/IPv6 addressing, and per-table routes; `start_server()` waits for `ss -SlH` to show the bound interface; `testup()` runs 12 expected-pass/expected-fail scenarios across bound/unbound server sockets and sysctl states.
- Dependencies/integration: sources `lib.sh`, loads `sctp` and `sctp_diag`, invokes `./sctp_hello`, `ip`, `ss`, `timeout`, and per-netns `sysctl`.
- Risks/study notes: clients intentionally share identical addresses across different namespaces, so correctness depends on namespace isolation; synchronization is polling-based and can fail on slow systems; cleanup depends on `pkill sctp_hello` and socket table quiescence.

## `sources/bpf-next/tools/testing/selftests/net/sk_bind_sendto_listen.c`
- Purpose: regression test around TCP Fast Open behavior when a bound IPv6 socket calls `sendto(MSG_FASTOPEN)` before another socket binds/listens on the same port.
- Important symbols/configuration: two `AF_INET6/SOCK_STREAM` sockets with `SO_REUSEADDR`; `fd1` binds and does TFO `sendto()` to `::`:20000, `fd2` binds same address/port, then expects its own TFO `sendto()` to fail before `listen()`.
- Dependencies/integration: plain libc socket APIs and `error()` reporting; likely paired with a kernel selftest harness that checks exit code only.
- Risks/study notes: relies on specific kernel semantics for zero-address IPv6 bind and TFO error behavior; uses `IPPROTO_IP` with IPv6 stream sockets, which is intentional test coverage but non-obvious.

## `sources/bpf-next/tools/testing/selftests/net/sk_connect_zero_addr.c`
- Purpose: verifies that connecting an IPv6 TCP socket to the unspecified address `::` on a bound/listening peer succeeds in the targeted kernel scenario.
- Important symbols/configuration: `fd1` binds/listens on `::`:20000; `fd2` connects to the same zero address/port.
- Dependencies/integration: simple libc networking test, exit status only.
- Risks/study notes: behavior is kernel-policy specific and could look odd in ordinary applications; the `error()` message on failed `connect()` says `"bind fd2"`, which is just diagnostic text noise.

## `sources/bpf-next/tools/testing/selftests/net/sk_so_peek_off.c`
- Purpose: validates `SO_PEEK_OFF` support and semantics for TCP and UDP over IPv4 and IPv6.
- Important symbols/configuration: `sk_peek_offset_probe()` checks option availability; `sk_peek_offset_test()` creates a connected pair, sets/gets the offset, peeks one byte at a time, checks auto-advancement, then flushes with `MSG_TRUNC` and expects offset reset.
- Dependencies/integration: uses `kselftest.h` status codes and `ksft_perror`; covers both availability probing and behavioral verification.
- Risks/study notes: requires kernel support across all protocol/family combinations to return full pass; buffer/offset expectations are exact and encode the ABI contract for `MSG_PEEK` statefulness.

## `sources/bpf-next/tools/testing/selftests/net/skf_net_off.c`
- Purpose: exercises classic socket filter access to `SKF_NET_OFF` on IPv6 UDP packets arriving via TAP/TUN, with optional fragmented NAPI path.
- Important symbols/configuration: `tun_open()` enables `IFF_TAP` and optionally `IFF_NAPI|IFF_NAPI_FRAGS`; `sk_set_filter()` attaches a classic BPF program that checks packet type, IPv6 next-header, and UDP destination port using `SKF_AD_OFF` and `SKF_NET_OFF`; `tun_write()` crafts Ethernet+IPv6+UDP+payload manually; `raw_read()` verifies the raw socket receives exactly one payload word.
- Dependencies/integration: depends on `/dev/net/tun`, classic BPF socket filter ABI, raw IPv6 UDP sockets, and prior TAP configuration; driven by `skf_net_off.sh`.
- Risks/study notes: tightly coupled to linearization/early-demux behavior and exact skb layout assumptions; the test comments explicitly call out required GRO and `ip_early_demux` settings, which are part of the test contract.

## `sources/bpf-next/tools/testing/selftests/net/skf_net_off.sh`
- Purpose: namespace wrapper that provisions a TAP device and runs `skf_net_off` in three modes: no filter, filter on linear skb, and filter with NAPI fragments.
- Important symbols/configuration: creates random namespace, configures `tap1`, sets MAC and IPv6 peer address, disables GRO and IPv4 early demux, then invokes `./skf_net_off` with `-i`, `-f`, `-F`.
- Dependencies/integration: requires `ip`, `ethtool`, `sysctl`, TAP support, and the compiled binary.
- Risks/study notes: environment-sensitive because it mutates namespace-local kernel networking toggles and assumes TAP/TUN support; cleanup only deletes the namespace.

## `sources/bpf-next/tools/testing/selftests/net/so_incoming_cpu.c`
- Purpose: kselftest harness for `SO_INCOMING_CPU` with `SO_REUSEPORT` listener groups, checking that connections land on the CPU-designated listening socket.
- Important symbols/configuration: fixture allocates one server per CPU (`get_nprocs()`); variants cover when the socket option is set (`BEFORE_REUSEPORT`, `BEFORE_LISTEN`, `AFTER_LISTEN`, `AFTER_ALL_LISTEN`); clients pin their own CPU with `sched_setaffinity()` before connecting; accepted sockets are validated via `getsockopt(SO_INCOMING_CPU)`.
- Dependencies/integration: uses `kselftest_harness.h`, `unshare(CLONE_NEWNET)`, `ip link set lo up`, and writable `/proc/sys/net/ipv4/*` sysctls.
- Risks/study notes: scales with CPU count and available ephemeral ports; assumes loopback SYN processing follows current thread affinity closely enough to drive reuseport selection; failures can come from scheduler or namespace setup, not only socket option logic.

## `sources/bpf-next/tools/testing/selftests/net/so_netns_cookie.c`
- Purpose: checks that `SO_NETNS_COOKIE` returns a nonzero namespace-unique cookie and changes after `unshare(CLONE_NEWNET)`.
- Important symbols/configuration: opens one TCP socket before and one after `unshare`, calls `getsockopt(SO_NETNS_COOKIE)`, then rejects zero or identical cookies.
- Dependencies/integration: pure libc/syscall test; locally defines `SO_NETNS_COOKIE` when headers are old.
- Risks/study notes: very focused ABI regression check; success depends on kernel support, not on network setup.

## `sources/bpf-next/tools/testing/selftests/net/so_rcv_listener.c`
- Purpose: UDP ancillary-data test for listener-side receive metadata, covering `SO_RCVMARK` and `SO_RCVPRIORITY`.
- Important symbols/configuration: CLI picks either `SO_MARK`/`SO_RCVMARK` via `-M` or `SO_PRIORITY`/`SO_RCVPRIORITY` via `-P`; receiver binds IPv4 or IPv6 based on whether the host string contains `:`; `recvmsg()` scans control messages and validates the received value against `opt.val`.
- Dependencies/integration: relies on Linux socket options `SO_RCVMARK` and `SO_RCVPRIORITY`, plus a cooperating sender not shown here.
- Risks/study notes: input family detection is simplistic but sufficient for literal addresses; the test only checks receipt-side cmsg propagation and not any routing or sender-side setup.

## `sources/bpf-next/tools/testing/selftests/net/so_txtime.c`
- Purpose: end-to-end sender/receiver test tool for `SO_TXTIME`, including delivery-time scheduling, receive-side timing validation, and transmit error-queue handling.
- Important symbols/configuration: global config tracks clock (`CLOCK_TAI` or `CLOCK_MONOTONIC`), port, allowed variance, optional mark, and start time; `timed_send` encodes `{payload, delay_us}` items parsed from CLI; `setsockopt_txtime()` verifies `SO_TXTIME` round-trips; TX mode sends one-byte datagrams with optional `SCM_TXTIME`, RX mode measures arrival times against `glob_tstart`, and error-queue readers decode `SO_EE_ORIGIN_TXTIME` plus `SO_EE_CODE_TXTIME_*`.
- Dependencies/integration: uses Linux timestamping/error queue APIs, UDP sockets, and is orchestrated by `so_txtime.sh` with namespace-local qdisc configuration.
- Risks/study notes: timing thresholds are intentionally tight and environment-sensitive; `parse_io()` converts delays from milliseconds-like CLI units into microseconds then nanoseconds, so preserving unit conventions matters; behavior differs depending on qdisc support (`fq` vs `etf`).

## `sources/bpf-next/tools/testing/selftests/net/so_txtime.sh`
- Purpose: regression harness for `SO_TXTIME` over veth-connected namespaces for IPv4 and IPv6, with both `fq` and optional `etf` qdiscs.
- Important symbols/configuration: provisions `NS1`/`NS2`, fixed MAC/IP pairs, schedules synchronized TX/RX runs using a future nanosecond start time from `date`, and wraps expected-pass vs expected-fail cases in `do_test`/`do_fail_test`.
- Dependencies/integration: requires `ip`, `tc`, `date`, `mktemp`, network namespaces, and the `so_txtime` binary; `tc qdisc replace ... etf` is treated as a feature probe.
- Risks/study notes: highly timing-sensitive and explicitly tolerates slow machines via `KSFT_MACHINE_SLOW`; correctness depends on both kernel scheduling and qdisc semantics.

## `sources/bpf-next/tools/testing/selftests/net/socket.c`
- Purpose: compact negative/positive coverage for `socket(domain, type, protocol)` argument handling.
- Important symbols/configuration: `socket_testcase` describes domain/type/protocol, expected result, and whether `EAFNOSUPPORT` is acceptable; `tests[]` covers `AF_MAX` invalidity and common TCP/UDP pairings; `run_tests()` compares actual errno strings against expected ones.
- Dependencies/integration: uses `kselftest.h` only for `ARRAY_SIZE`; standalone exit status signals pass/fail.
- Risks/study notes: accepts `EAFNOSUPPORT` for some otherwise valid cases to handle kernels built without a protocol family; diagnostic on unexpected success uses `errno` after `close()`, which is not very meaningful but only affects the message.

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dt46_l3vpn_test.sh`
- Purpose: full topology selftest for SRv6 `End.DT46` L3VPN, validating both IPv4 and IPv6 tenant-isolated VRF forwarding over an IPv6 SRv6 core.
- Important symbols/configuration: `LOCALSID_TABLE_ID=90`, tenant VRF tables `100/200`, locator/service prefixes, and helper functions `setup_rt_networking`, `setup_hs`, `setup_vpn_config`; `setup_vpn_config()` installs seg6 encap routes in VRFs plus `seg6local action End.DT46 vrftable <tid>` on egress and a localsid rule for `fc00::/16`.
- Dependencies/integration: sources `lib.sh`; requires root, `ip`, `ping`, `vrf` support, proxy ARP/NDP sysctls, network namespaces, and kernel SRv6/VRF support.
- Risks/study notes: topology is elaborate and stateful, with repeated per-node sysctl mutations; validation is black-box connectivity/isolation only, so route-programming bugs may surface as generic ping failures; cleanup depends on `cleanup_all_ns`.

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dt4_l3vpn_test.sh`
- Purpose: IPv4-only analogue of the DT46 VPN test, focused on SRv6 `End.DT4` decapsulation into tenant VRFs.
- Important symbols/configuration: similar structure to DT46 but only builds IPv4 host addressing and `seg6local action End.DT4`; host-side routing checks only use IPv4 pings.
- Dependencies/integration: same general dependencies as DT46, minus IPv6 tenant traffic validation.
- Risks/study notes: narrower data-plane surface makes it a cleaner reference for DT4-specific behavior; route and proxy-ARP setup are central, since there is no IPv6 host traffic to cross-check the topology.

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dt6_l3vpn_test.sh`
- Purpose: IPv6-only SRv6 `End.DT6` L3VPN selftest with per-tenant VRFs and isolation checks.
- Important symbols/configuration: mirrors DT4/DT46 structure but uses only IPv6 host prefixes, NDP proxying, and `seg6local action End.DT6`.
- Dependencies/integration: depends on `lib.sh`, root, `ip`, `ping`, `vrf`, IPv6 forwarding, and SRv6 support.
- Risks/study notes: useful as the minimal DT6-specific reference because it removes IPv4 interactions; like sibling scripts, correctness depends on exact localsid rules and per-VRF route programming.

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dx4_netfilter_test.sh`
- Purpose: tests that SRv6 `End.DX4` decapsulation cooperates with netfilter PREROUTING hooks when `net.netfilter.nf_hooks_lwtunnel=1`.
- Important symbols/configuration: two-router/two-host topology without VRFs; `setup_rt_netfilter()` enables lwtunnel netfilter and installs raw-table `rpfilter --invert -j DROP`; `setup_vpn_config()` uses `seg6local action End.DX4 nh4 ... dev veth-t100`.
- Dependencies/integration: needs root, `ip`, `iptables`, SRv6 DX4 support, namespace support, and working IPv4 ping.
- Risks/study notes: script text and helper names still reflect copied DT4 ancestry; netfilter coverage is indirect via preserved connectivity, so failures may come from either SRv6 or rpfilter path handling.

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dx6_netfilter_test.sh`
- Purpose: IPv6 counterpart of the DX4 netfilter test, validating `End.DX6` with lwtunnel netfilter hooks enabled.
- Important symbols/configuration: same pattern as DX4 but uses IPv6 host/core addresses, `ip6tables`, NDP proxying, and `seg6local action End.DX6 nh6 ...`.
- Dependencies/integration: requires root, `ip`, `ip6tables`, SRv6 DX6 support, and namespace-based IPv6 connectivity.
- Risks/study notes: comments still mention DX4 in places, so behavior should be read from commands rather than prose; like DX4, it asserts success through ping continuity after PREROUTING/rpfilter enablement.

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_flavors_test.sh`
- Purpose: topology-scale selftest for SRv6 End “flavors”, specifically `psp` on `End` behavior, including both flavor support probing and traffic validation.
- Important symbols/configuration: randomized namespace suffixing avoids collisions; routers get local SID table entries for plain `End` (`fcff:x::000e`) and PSP-flavored `End` (`fcff:x::0ef1`); `__setup_rt_policy()` composes inline seg6 policies from compact router descriptors like `3:noflv 4:psp 2:psp`.
- Dependencies/integration: requires `ip`, `ping`, `sysctl`, text utilities, dummy device support, and kernel/iproute2 support for `flavors psp`; uses no `lib.sh`, so it carries its own helpers and cleanup logic.
- Risks/study notes: support detection is explicit and good study material (`test_iproute2_supp_or_ksft_skip`, `test_kernel_supp_or_ksft_skip`); policy encoding and SID naming are central to understanding how PSP is exercised with `SL>1` vs `SL=1`.

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_next_csid_l3vpn_test.sh`
- Purpose: comprehensive SRv6 NEXT-C-SID flavor selftest combining control-plane validation of C-SID container layouts with data-plane IPv4/IPv6 L3VPN traffic over VRFs.
- Important symbols/configuration: defines locator block/node-function encoding via `LCBLOCK_ADDR`, `LCNODEFUNC_FMT`, `build_ipv6_addr()`, `build_csid()`, `build_lcnode_func_prefix()`; `setup_rt_local_sids()` installs `End flavors next-csid` routes and ordinary `End.DT46` decap SIDs; `CSID_CONTAINER_CFGS` drives acceptance/rejection tests for `lblen`/`nflen`; `__setup_l3vpn()` builds one-SID and two-SID policies using `encap.red`.
- Dependencies/integration: sources `lib.sh`; needs root, `ip`, `ping`, `sysctl`, `grep`, `cut`, dummy device support, `vrf`, and iproute2/kernel support for `next-csid`.
- Risks/study notes: this is the densest ABI/configuration file in the set because it tests both address-encoding logic and runtime forwarding; many helper functions construct addresses by string concatenation, so off-by-nibble mistakes are the main maintenance hazard; good file to study for practical SRv6 compressed-SID route programming patterns.
