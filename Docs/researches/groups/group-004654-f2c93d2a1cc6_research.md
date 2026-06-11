## `sources/bpf-next/tools/testing/selftests/net/srv6_end_x_next_csid_l3vpn_test.sh`
- Purpose: end-to-end selftest for SRv6 `End.X` with `next-csid` flavor in an L3 VPN topology. It validates both dataplane reachability and control-plane acceptance/rejection of C-SID container layout parameters.
- Important symbols/config: `LOCALSID_TABLE_ID=90`, `VRF_TID=100`, locator constants `VPN_LOCATOR_SERVICE=fcff`, `LCBLOCK_ADDR=fcbb0000`, `LCBLOCK_BLEN=32`, `LCNODEFUNC_BLEN=16`, `DT46_FUNC=0d46`, `HEADEND_ENCAP=encap.red`. `CSID_CONTAINER_CFGS` drives valid/invalid `(lblen,nflen)` matrix tests.
- Core implementation: builds synthetic routers/hosts in netns, wires veths, installs `seg6local End.X` routes via `set_end_x_nextcsid()` / `set_end_x_ll_nextcsid()`, programs VPN policies in `__setup_l3vpn()`, and constructs compressed SID/container strings with `build_ipv6_addr()`, `build_csid()`, `build_lcnode_func_prefix()`.
- Dependencies/integration: depends on `lib.sh` for namespace lifecycle (`setup_ns`, `cleanup_all_ns`) and `ksft_skip`; uses `ip`, `ping`, `sysctl`, `grep`, `cut`, `modprobe`. Tests kernel + iproute2 support for `next-csid`, dummy devices, and VRF strict mode.
- Risks/study notes: heavy use of global mutable state and `eval`-based namespace name indirection; invalid config tests assume `ip route` fails with exit code `2`; compressed SID formatting is string-based, so locator-length changes require careful review of address builders and route rules.

## `sources/bpf-next/tools/testing/selftests/net/srv6_hencap_red_l3vpn_test.sh`
- Purpose: validates SRv6 `H.Encaps.Red` behavior for IPv4/IPv6 L3 VPNs, including multi-hop End/End.DT46 paths, host isolation between VPNs, and optional per-route tunnel source (`tunsrc`) behavior.
- Important symbols/config: `END_FUNC=000e`, `DT46_FUNC=0d46`, `LOCALSID_TABLE_ID=90`, `VRF_TID=100`, `HAS_TUNSRC=false`. `setup_rt_local_sids()` installs local `End` and `End.DT46` behaviors; `__setup_rt_policy()` emits `encap seg6 mode encap.red`.
- Core implementation: creates four-router/four-host topology, then programs directional policies for hs1/hs2 dual-stack VPN and hs3/hs4 IPv6-only VPN. `check_tunsrc_support()` probes both `ip route` syntax and `ip6tables` raw-table availability before enabling tunsrc-specific validation.
- Dependencies/integration: sources `lib.sh`; relies on `ip`, `ping`, `sysctl`, `grep`, optional `ip6tables`, and kernel support for VRF plus `encap.red`. Raw-table rules on decap routers are used as the verification mechanism for tunnel source selection.
- Risks/study notes: `HAS_TUNSRC` gates meaningful extra coverage, so behavior differs by runtime environment; `create_router()` here defers sysctl configuration to `setup_rt_networking()`, unlike some sibling tests; isolation assertions are behavioral only and do not inspect packet headers directly.

## `sources/bpf-next/tools/testing/selftests/net/srv6_hl2encap_red_l2vpn_test.sh`
- Purpose: tests SRv6 `H.L2Encaps.Red` for L2 VPN transport of IPv4/IPv6-carrying Ethernet frames between two hosts across SRv6 routers.
- Important symbols/config: `DUMMY_DEVNAME=dum0`, `RT2HS_DEVNAME=veth-hs`, `END_FUNC=000e`, `DX2_FUNC=00d2`, `MAC_PREFIX=00:00:00:c0:01`. `setup_decap()` installs `seg6local action End.DX2`.
- Core implementation: routers are configured with local `End` behaviors and decap `End.DX2`; `setup_l2vpn()` rewrites host/router MAC addresses to emulate L2 adjacency, installs neighbor entries, then programs IPv4 and IPv6 `l2encap.red` routes toward the remote host.
- Dependencies/integration: depends on `lib.sh` netns helpers and on `ip`, `ping`, `sysctl`, `grep`, dummy netdevice support, and iproute2 `l2encap.red` parsing.
- Risks/study notes: correctness depends on manual MAC/neighbor programming and on re-adding IPv6 addresses after MAC changes in `set_mac_address()`; `setup_l2vpn()` calls `setup_decap "${rtsrc}"`, which is easy to misread because decap happens on the router numerically matching the destination host ID in this topology.

## `sources/bpf-next/tools/testing/selftests/net/srv6_iptunnel_cache.sh`
- Purpose: regression test for seg6 lwtunnel dst-cache isolation between forwarded and locally generated packets on the same CPU.
- Important symbols/config: fixed SID `fc00::100`, destination `cafe::1`, static MACs, route-table `100`, and an `ip rule add iif veth-r0 lookup 100` that makes the SID reachable only for forwarded traffic.
- Core implementation: sets up three namespaces (`NS_SRC`, `NS_RTR`, `NS_DST`), installs an encap route on the router, a blackhole route for the SID in `main`, and an `End.DT6` decap route on the destination. `test_cache_isolation()` does local ping fail -> forwarded ping succeed -> local ping must still fail.
- Dependencies/integration: sources `lib.sh`; requires `ip`, `ping`, `sysctl`, `taskset`. The per-CPU nature of dst_cache is handled explicitly with `taskset -c 0`.
- Risks/study notes: this is a narrowly targeted repro, so any topology break causes `SKIP` instead of `FAIL`; the test is sensitive to CPU affinity semantics and assumes the cache-sharing bug would manifest only when both paths hit the same CPU.

## `sources/bpf-next/tools/testing/selftests/net/stress_reuseport_listen.c`
- Purpose: stress utility that binds many IPv6 `SO_REUSEPORT` listeners on port 443 across many VIPs, then measures `listen()` time for all sockets.
- Important symbols/config: `IP6_LADDR_START="2401:dead::1"`, `IP6_LPORT=443`, globals `nr_vips` and `nr_socks_per_vip`. `bind_reuseport_sock6()` increments `sa6.sin6_addr.s6_addr32[3]` per VIP.
- Core implementation: allocates an FD array of size `nr_vips * nr_socks_per_vip`, creates/binds all sockets first, then times the `listen()` loop using `CLOCK_MONOTONIC`.
- Dependencies/integration: standalone helper invoked by the companion shell wrapper in a namespace with `ip_nonlocal_bind=1`; uses libc networking and GNU `error()` for fatal exits.
- Risks/study notes: no overflow checks around `nr_vips * nr_socks_per_vip`; timing print divides by `NSEC_PER_USEC` but labels output as a single fractional field, so the formatting is coarse rather than a strict `sec.usec` conversion.

## `sources/bpf-next/tools/testing/selftests/net/stress_reuseport_listen.sh`
- Purpose: shell harness for the reuseport stress binary.
- Important symbols/config: raises `ulimit -n` to `24100`, enables `net.ipv6.ip_nonlocal_bind=1` in a fresh namespace, then runs `./stress_reuseport_listen 300 80`.
- Dependencies/integration: sources `lib.sh` for `setup_ns`/`cleanup_ns`; assumes the compiled helper exists in the current directory and that the shell can raise its file-descriptor limit.
- Risks/study notes: this is environment-sensitive; failures may come from RLIMIT_NOFILE, missing binary build, or namespace/sysctl setup rather than kernel reuseport behavior itself.

## `sources/bpf-next/tools/testing/selftests/net/tap.c`
- Purpose: kselftest-harness test for macvtap/TAP packet handling, including valid virtio-net packets and a crafted invalid Ethernet-protocol case that should be rejected with `EINVAL`.
- Important symbols/config: fixed device names `xmacvtap0`/`xdummy0`, source/dest MACs, `TEST_PACKET_SZ`, and low-level rtnetlink builders (`rtattr_add*`, `dev_create`, `dev_delete`).
- Core implementation: `FIXTURE_SETUP` creates a dummy lower device and a macvtap on top of it, opens `/dev/tap<ifindex>`, and attaches with `TUNSETIFF`. Packet builders synthesize virtio headers, Ethernet, IPv4, and UDP checksums; three tests write those packets to the TAP FD.
- Dependencies/integration: depends on `kselftest_harness.h`, Linux rtnetlink/macvtap/tun APIs, and `/dev/tap*` access. This is a direct user/kernel ABI exerciser rather than a shell-based netns test.
- Risks/study notes: `opentap()` uses `strcpy` into `ifr.ifr_name` and assumes `devname` fits; `dev_create()` checks only send success, not rtnetlink ACK payload contents; crafted packet helpers are precise ABI fixtures worth studying for virtio/TAP expectations.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/Makefile`
- Purpose: build glue for TCP-AO selftests, generating IPv4 and IPv6 variants and a shared static support library.
- Important symbols/config: `TEST_BOTH_AF` enumerates common test sources; `_ipv4` and `_ipv6` binaries are synthesized into `TEST_GEN_PROGS`. Static library is `$(OUTPUT)/lib/libaotst.a`.
- Core implementation: compiles `lib/*.c` into archive objects, links each test twice, and injects per-target flags such as `-DIPV6_TEST`, `-DTEST_ICMPS_ACCEPT`, and `-lm` for `bench-lookups`.
- Dependencies/integration: includes `../../lib.mk`, depends on kernel headers via `$(KHDR_INCLUDES)` and `../../../../include/`. `HOSTAR` is used for the archive step.
- Risks/study notes: all feature selection is compile-time, so reading a single `.c` file requires tracking whether `_ipv4`, `_ipv6`, or target-specific `CFLAGS` materially change behavior.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/bench-lookups.c`
- Purpose: benchmark TCP-AO key lookup costs for add/delete/connect paths as key counts scale.
- Important symbols/config: `nr_keys[] = {512,1024,2048,4096,8192}`, `BENCH_NR_ITERS=100`, `bench_stats` with Welford accumulation, and global `test_ips` shared between threads.
- Core implementation: server side installs many AO keys and routes, then benchmarks key deletion/re-addition and accepts connections; client side binds to many source IPs, installs one AO key per socket, and measures connect latency. `measure_call()` centralizes nanosecond timing.
- Dependencies/integration: built against `aolib.h` and its helpers for namespace setup, socket creation, route programming, AO setsockopt wrappers, synchronization, and counter assertions.
- Risks/study notes: `test_print_stats()` appears to compute stddev from `bs->mean` instead of `bs->s2`, so reported deviation is likely wrong; `client_fn()` prints “random-search” after calling `bench_connect_client(..., false)`, which looks like a copy/paste bug in the benchmark mode selection.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/connect-deny.c`
- Purpose: negative matrix for TCP-AO connection establishment, covering absent AO, wrong password, wrong IDs, address mismatch, prefix matching, and expected counter/tracepoint behavior.
- Important symbols/config: `test_add_key_maclen()` exposes custom `maclen`; `try_accept()` and `try_connect()` coordinate server/client outcomes using `sk_pair` and `fault_t` expectations such as `FAULT_TIMEOUT` and `FAULT_KEYREJECT`.
- Core implementation: server creates a listening socket and conditionally installs AO keys, then checks accept behavior and socket/netns counters; client mirrors scenarios and additionally registers expected trace events via `trace_ao_event_expect()` / `trace_hash_event_expect()`.
- Dependencies/integration: tightly coupled to `aolib` socket, tracing, counter, and synchronization helpers. Compile-time AF selection comes from the Makefile-generated `_ipv4` / `_ipv6` targets.
- Risks/study notes: correctness depends on synchronized dual-thread progression and on kernel tracepoints/counters matching expected semantics; some cases intentionally treat timeout or refusal as equivalent acceptable denial modes.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/connect.c`
- Purpose: basic positive TCP-AO connectivity test with packet exchange and counter verification.
- Important symbols/config: uses `DEFAULT_TEST_PASSWORD`, `test_server_port`, `nr_packets=20`, and compares `TCPAOGood` netstat deltas plus per-socket AO counters.
- Core implementation: server listens, adds an AO key, accepts once, and runs `test_server_run()`. Client connects with the same key, snapshots netstat and AO counters, runs `test_client_verify()`, then asserts counter growth.
- Dependencies/integration: minimal consumer of `aolib`; acts as the baseline “happy path” against which more complex AO tests build.
- Risks/study notes: the server unconditionally ends with `test_fail("server served: %zd", bytes)`, so the visible pass/fail outcome relies on harness conventions elsewhere; this file is useful mainly for tracing the minimal API sequence for a successful AO session.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/icmps-accept.c`
- Purpose: validates the mode where AO sockets accept otherwise hard ICMP errors (`TEST_ICMPS_ACCEPT` build variant).
- Important symbols/config: `tcpao_icmps="TCPAODroppedIcmps"`, AF-dependent counter names (`InDestUnreachs` vs `Icmp6InDestUnreachs`), and macros `test_icmps_fail` / `test_icmps_ok` flipped by `TEST_ICMPS_ACCEPT`.
- Core implementation: server enables AO plus `accept_icmps`, then sets `IP_RECVERR`/`IPV6_RECVERR` and keeps serving while the client continuously sends data and injects raw ICMP/ICMPv6 destination-unreachable packets built by hand.
- Dependencies/integration: requires raw socket capability, TCP repair access on the client (`get_rcv_nxt()`), and extensive `aolib` support for counters, messaging, synchronization, and trace-friendly failure handling.
- Risks/study notes: the client loops forever until the connection breaks; the test’s actual verdict comes from the server side surviving long enough and counters increasing. Packet crafting code is ABI-sensitive and duplicated in the discard variant.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/icmps-discard.c`
- Purpose: validates the default RFC5925 behavior where AO sockets ignore specified ICMP hard errors and keep the connection alive.
- Important symbols/config: nearly identical structure to `icmps-accept.c`, but without enabling `accept_icmps`; expected counter mask includes `TEST_CNT_AO_DROPPED_ICMP`.
- Core implementation: same raw-packet ICMP/ICMPv6 injection path, same server `serve_interfered()` logic, but success means the connection survives and the dropped-ICMP counters increase.
- Dependencies/integration: same as the accept variant; behavior is selected by target naming and Makefile flags rather than by runtime logic.
- Risks/study notes: because the file is almost duplicate code, divergences between the two variants can easily become maintenance bugs; when comparing behavior, focus on the `TEST_ICMPS_ACCEPT` macro and expected counter assertions rather than packet-generation code.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/key-management.c`
- Purpose: broad TCP-AO management test suite covering key add/delete semantics, current/rnext selection, listen vs established socket behavior, VRF matching, algorithm/maclen coverage, repair restrictions, and rotation/rollover flows.
- Important symbols/config: `SECOND_PASSWORD`, `test_vrf_ifindex=200`, `test_vrf_tabid=42`, `struct test_key`, `struct key_collection`, algorithm list `test_algos[]`, and many helpers around `TCP_AO_ADD_KEY`, `TCP_AO_DEL_KEY`, `TCP_AO_INFO`, and `TCP_AO_GET_KEYS`.
- Core implementation: builds randomized or patterned key collections, populates sockets with matching and non-matching keys, drives client/server traffic through synchronized phases, and verifies both key material (`verify_keys()`) and per-key/per-socket counters (`verify_counters()`).
- Dependencies/integration: this is the heaviest `aolib` consumer, using namespace/VRF helpers, netstat, tracing, repair gating, routing, and counter APIs. Server and client threads coordinate multi-stage scenarios through `synchronize_threads()`.
- Risks/study notes: very stateful and mutation-heavy; understanding requires tracking which side owns `sndid` vs `rcvid`, and when `used_on_client_tx` / `used_on_server_tx` flags are set. Some paths are marked `FAULT_FIXME`/`test_xfail`, documenting known kernel behavior gaps rather than strict regressions.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/aolib.h`
- Purpose: central public helper API for TCP-AO selftests, wrapping namespace setup, routing, sockets, AO/MD5 setsockopt helpers, counters, tracing, synchronization, and repair utilities.
- Important symbols/config: test address macros (`TEST_SERVER_IP`, `TEST_CLIENT_IP`, `TEST_NETWORK`), default crypto settings (`DEFAULT_TEST_PASSWORD`, `DEFAULT_TEST_ALGO`), counter bitmasks (`TEST_CNT_*`), `fault_t`, `enum test_needs_kconfig`, and `union tcp_addr`.
- Core implementation: mostly inline convenience wrappers over out-of-line helpers, plus formatted reporting macros (`test_ok`, `test_fail`, `test_error`) that integrate with kselftest output. It also defines the type contracts for AO key/counter/repair/tracer subsystems.
- Dependencies/integration: included by all TCP-AO C tests and library files; depends on Linux TCP/AO UAPI structs and on external ksft-style message sinks (`__test_ok`, `__test_fail`, etc.).
- Risks/study notes: many semantics are hidden behind wrappers, so tracing a test often requires jumping from this header into `lib/*.c`. AF-specific behavior is compile-time via `IPV6_TEST`, which changes address sizes, prefixes, and helper types throughout the suite.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/ftrace-tcp.c`
- Purpose: TCP-specific tracepoint expectation/matching layer built on the generic ftrace facility.
- Important symbols/config: `trace_event_names[]` maps `enum trace_events` to kernel event names; `expected_trace_point` stores required and optional match fields; `exp_tps` is the mutable expected-event registry guarded by `exp_tps_mutex`.
- Core implementation: parses saved trace lines into `trace_point` structs, matches them against expected events in `lookup_expected_event()`, and reports unmatched expectations or unexpected preserved lines in `print_match_stats()` / `check_free_events()`.
- Dependencies/integration: plugs into generic tracer creation via `create_ftracer()` and `setup_trace_event()` from `ftrace.c`; uses namespace cookies `ns_cookie1/ns_cookie2` for trace filters.
- Risks/study notes: parsing is string-format fragile and tied to exact tracepoint output layout; matching is linear over expectations, which is acceptable for selftests but not scalable. Good file to study for how AO tests assert kernel-internal events without BPF/perf tooling.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/ftrace.c`
- Purpose: generic tracefs instance manager for selftests, including mount/unmount, per-instance configuration, background `trace_pipe` reader thread, buffering, and cleanup.
- Important symbols/config: temporary mount path `ksft-ftrace-XXXXXX`, global `ns_cookie1/ns_cookie2`, `struct test_ftracer`, and per-tracer callbacks `process_line`, `destructor`, `expecting_more`.
- Core implementation: mounts tracefs, creates `instances/ksft-*`, disables trace options, sizes buffers, spawns a cancellable reader thread that feeds lines to client code, and performs a timed final wait for expected events before teardown.
- Dependencies/integration: used indirectly through `test_setup_tracing()` and `setup_aolib_ftracer()`. Requires kernel support for tracefs and namespace cookies.
- Risks/study notes: thread cancellation and destructor ordering are subtle; error handling mostly records failures for later reporting rather than aborting immediately. The saved-line buffer is fixed-size, so noisy traces can overflow into “too many lines” behavior.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/kconfig.c`
- Purpose: runtime feature detector for kernel capabilities required or optionally consumed by TCP-AO selftests.
- Important symbols/config: `enum test_needs_kconfig`, static `kconfig[]` table of probe functions, and human-readable `tests_skip_reason[]`.
- Core implementation: lazily probes support for netns, veth, TCP-AO, TCP-MD5, VRF, and ftrace, caching the resulting errno-style status under a mutex. Probes are behavioral, e.g. attempting `setsockopt(TCP_AO_ADD_KEY)` or creating a VRF/veth.
- Dependencies/integration: called through `kernel_config_has()` from both tests and helper layers. `has_ftrace()` delegates to `test_setup_tracing()`, so feature detection can have side effects.
- Risks/study notes: this is not true Kconfig parsing; it infers support from live-kernel behavior, which is better for selftests but can conflate “disabled”, “unsupported”, and “permission/environment” failures.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/netlink.c`
- Purpose: minimal rtnetlink helper library for creating veth/VRF devices, assigning addresses, adding routes, and bringing links up.
- Important symbols/config: `MAX_PAYLOAD=2048`, reusable helpers `rtattr_pack()`, `rtattr_begin()/end()`, and request builders `__add_veth`, `__ip_addr_add`, `__ip_route_add`, `__add_vrf`, `__link_set_up`.
- Core implementation: manually constructs rtnetlink messages and checks `NLMSG_ERROR` replies. Public wrappers open/close a route netlink socket per operation and expose simple APIs matching `aolib.h`.
- Dependencies/integration: foundational for namespace/network setup in TCP-AO tests; avoids shelling out to `ip`.
- Risks/study notes: `netlink_sock()` has a suspicious `seq_nr++` instead of `(*seq_nr)++`, so sequence-number reuse may be unintended; ACK parsing is minimal and assumes single-message replies.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/proc.c`
- Purpose: parser for `/proc/thread-self/net/{netstat,snmp,snmp6}` that turns kernel counters into queryable in-memory structures.
- Important symbols/config: linked-list `struct netstat` keyed by header name and per-header dynamic arrays of `struct netstat_counter`.
- Core implementation: `netstat_read_type()` parses paired header/value lines from `netstat` and `snmp`, while `snmp6_read()` handles the one-counter-per-line IPv6 format. Helpers then support lookup, diff printing, and single-counter fetches.
- Dependencies/integration: used by AO tests for netns-global counter assertions like `TCPAOGood`, `TCPAODroppedIcmps`, and ICMP statistics.
- Risks/study notes: parser assumes proc formatting remains stable; it intentionally reads `thread-self` instead of `/proc/net/*` so counters reflect the current thread’s netns rather than the thread-group leader’s netns.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/repair.c`
- Purpose: simplified TCP repair support for checkpointing and restoring established TCP-AO sockets.
- Important symbols/config: `struct tcp_sock_state`, queue helpers around `TCP_REPAIR_QUEUE`, `TCP_QUEUE_SEQ`, `TCP_REPAIR_WINDOW`, and AO-specific `TCP_AO_REPAIR`.
- Core implementation: `__test_sock_checkpoint()` snapshots socket info, queues, repair window, MSS, and timestamp state; `__test_sock_restore()` replays that state onto a repair-enabled socket, restoring queues and options before exiting repair mode. Separate AO checkpoint/restore helpers manage AO-specific repair images.
- Dependencies/integration: exposed through `aolib.h` and used by higher-level AO restoration tests not shown here; depends on privileged TCP repair socket options and related ioctls.
- Risks/study notes: explicitly documented as over-simplified and limited to established sockets; queue restoration uses iterative `send()` chunking and assumes kernel behavior compatible with this narrow test harness rather than full CRIU-grade recovery.
