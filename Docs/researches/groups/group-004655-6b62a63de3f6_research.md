## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/setup.c`
- Purpose: common TCP-AO selftest harness setup for namespaces, veth wiring, thread coordination, result reporting, and optmem sysctl management.
- Important symbols: `__test_*()` wrappers serialize kselftest output via `ksft_print_lock`; `failed` / `skipped` drive `test_exit()`; destructor registry `test_add_destructor()` plus ELF destructor `test_destructor()` guarantees cleanup and final exit status.
- Namespace flow: `open_netns()`, `unshare_open_netns()`, `switch_ns()`, `switch_save_ns()`, `switch_close_ns()` manage `CLONE_NEWNET`; `init_namespaces()` creates `outside`, `parent`, and `child` netns FDs; `veth_name` is fixed as `"ktst-veth"`.
- Threading/integration: `synchronize_threads()` is a two-stage barrier for multi-threaded peer tests; thread-local `this_ip_addr` / `this_ip_dest` carry per-peer addressing into `peer1` / `peer2`; `__test_init()` validates required kernel configs, seeds RNG, creates namespaces/veth, starts optional peer thread, then runs the main peer function.
- Sysctl handling: `test_get_optmem()` / `test_set_optmem()` abstract `/proc/sys/net/core/optmem_max`, including pre/post-v6.7 namespacing behavior via `is_optmem_namespaced()`, and auto-register restoration through a destructor.
- Risks/study notes: global state is intentionally non-reentrant (`saved_optmem`, namespace FDs, barrier state); comments explicitly warn optmem-changing tests should not run in parallel; `new_pthread_entry()` exits the process if peer function returns, so peers are expected to be terminal.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/sock.c`
- Purpose: socket-side helpers for TCP-AO/TCP-MD5 tests: listen/connect setup, polling, AO key/info getsockopt/setsockopt helpers, counter collection, and echo-style client/server traffic loops.
- Important symbols: `test_server_port = 7010`; `__test_listen_socket()` binds to `veth_name`, sets nonblocking mode, and listens; `__test_connect_socket()` supports async or blocking connect completion via `select()`/`SO_ERROR`.
- AO/MD5 ABI coverage: `__test_set_md5()` fills `struct tcp_md5sig` for `TCP_MD5SIG_EXT`; `test_prepare_key_sockaddr()` prepares `struct tcp_ao_add`; `test_get_one_ao()`, `test_get_ao_info()`, `test_set_ao_info()` exercise `TCP_AO_GET_KEYS` and `TCP_AO_INFO`.
- Counter integration: `test_get_tcp_counters()` merges per-netns `netstat_*` counters with per-socket/per-key AO stats from getsockopt; `test_cmp_counters()` and `test_assert_counters_*()` validate monotonicity and expected deltas.
- Traffic helpers: `_test_server_run()` is an echo loop gated by `__test_skpair_poll()`; `test_client_loop()` sends randomized chunks, receives echoed bytes, and verifies payload integrity.
- Risks/study notes: polling logic depends on synchronized peers and sideband error propagation through shared `volatile int *err`; `test_cmp_getsockopt_setsockopt()` encodes kernel-specific normalization for `"cmac(aes128)"` vs `"cmac(aes)"` and default MAC length 12, which is critical when interpreting failures.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/utils.c`
- Purpose: small utility layer for buffer randomization, formatted file writes, and wildcard socket address constants.
- Important symbols: `randomize_buffer()` fills whole `int` words with `rand()` and copies a partial tail from one extra random word; `test_echo()` formats with `test_snprintf()` and writes to a file in append or truncate mode.
- Dependencies: relies on `aolib.h` for declarations and `test_snprintf()`; uses stdio allocation/free patterns directly.
- Integration role: supports traffic tests that need pseudo-random payloads and helpers that need quick proc/sysfs file writes.
- Risks/study notes: `randomize_buffer()` uses `void *` pointer arithmetic (`buf + ...`), which is a GNU C extension; randomness is only libc `rand()`, sufficient for tests but not cryptographic.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/restore.c`
- Purpose: validates that an established TCP-AO connection can be checkpointed and restored with TCP repair, and that corrupted AO repair state breaks the connection in expected ways.
- Important symbols/config: fixed workload `nr_packets = 20`, `msg_len = 100`, `quota = 2000`; `fault(type)` maps injected scenarios like wrong ISN or wrong SEQ-extension values.
- Flow: server uses `try_server_run()` to accept, exchange pre-restore traffic, then continue serving on the peer-restored connection; client uses `test_get_sk_checkpoint()` and `test_sk_restore()` to dump `struct tcp_sock_state` plus `struct tcp_ao_repair`, kill the old socket, restore onto a new socket, and resume traffic.
- Dependencies/integration: depends heavily on `aolib` repair helpers such as `test_enable_repair()`, `test_sock_checkpoint()`, `test_ao_checkpoint()`, `test_sock_restore()`, `test_ao_restore()`, and event expectation helpers like `trace_ao_event_expect()`.
- Verification: compares per-socket and netns counters before/after restore, checks `TCPAOGood`/`TCPAOBad`, and expects timeout/failure when `snt_isn`, `rcv_isn`, `snd_sne`, or `rcv_sne` are perturbed.
- Risks/study notes: comments explicitly say this is an over-simplified TCP repair path for `TCP_ESTABLISHED` only; counter expectations differ for send-vs-receive SNE corruption, so failures need to be read with the directionality in mind.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/rst.c`
- Purpose: checks that both active and passive TCP resets carry valid TCP-AO signatures, using separate kernel code paths.
- Important symbols/config: `quota = 1000`, `packet_sz = 100`, `backlog = 0` to force a single queued connection; `close_forced()` uses `SO_LINGER {1,0}` to trigger abortive close.
- Active-RST path: `test_server_active_rst()` closes a listening socket with queued connections and validates AO counters; `test_client_active_rst()` opens three clients to cover accepted, accept-queued, and request-sock-queued cases, then inspects `SO_ERROR` for `ECONNRESET`.
- Passive-RST path: `test_client_passive_rst()` checkpoints client state, waits for server close/TIME-WAIT transition, corrupts `img.out.seq`, restores the socket, and expects a passive reset on further data; `test_server_passive_rst()` provides the server side and counter snapshots.
- Dependencies/integration: uses AO repair helpers, `netstat_read()`, traffic helpers, and barrier synchronization between server/client phases.
- Risks/study notes: passive reset logic is intentionally timing-sensitive and includes a `sleep(TEST_RETRANSMIT_SEC)` workaround; the source documents this as “ugly and dirty,” so flakes are most likely around FIN/ACK ordering and TIME-WAIT state timing.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/self-connect.c`
- Purpose: exercises TCP-AO on loopback self-connect sockets, including symmetric key IDs and repair/restore on a self-connected socket.
- Important symbols/config: `local_addr` is configured on `lo`; `setup_lo_intf()` picks `::1/128` for IPv6 or `127.0.0.1/8` for IPv4; `tcp_self_connect()` can test same key IDs, different key IDs, and repair-based restore.
- Flow: creates one socket, installs AO keys (single or paired opposite `sndid`/`rcvid`), binds and connects to itself via `__test_connect_socket(..., "lo", ...)`, runs echo verification, then optionally checkpoints/restores onto a new port and re-verifies.
- Dependencies/integration: depends on `test_add_key()`, `test_add_repaired_key()`, repair helpers, `trace_ao_event_expect()` for `TCP_AO_RNEXT_REQUEST`, and counter readers.
- Verification: checks both `TCPAOGood` netstat growth and per-socket AO counters; restore mode intentionally shifts port numbers before restore.
- Risks/study notes: restore with different key IDs intentionally re-adds keys in reversed order and expects `rnext` changes from first-segment negotiation, so event order matters more than raw socket survival.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/seq-ext.c`
- Purpose: validates TCP-AO sequence-extension behavior across 32-bit SEQ rollover after migrating a live connection to new sockets/ports.
- Important symbols/config: `nr_packets = 1000`, `msg_len = 1000`, `quota = 1,000,000`; `test_adjust_seqs()` moves `img->in.seq`/`img->out.seq` close to `UINT32_MAX` and updates related window-tracking fields.
- Restore logic: both peers checkpoint state, kill the original socket, increment port numbers, adjust sequence numbers, restore with `test_sk_restore()`, and continue traffic through rollover.
- Verification: expects `TCPAOGood` to increase, `TCPAOBad` to stay zero, and post-run `struct tcp_ao_repair` to show non-zero `snd_sne` and `rcv_sne`; server additionally sets explicit `trace_ao_event_sne_expect()` expectations for send/receive SNE updates on both directions.
- Dependencies: same TCP-AO repair helpers plus traffic/counter helpers from the library.
- Risks/study notes: the test’s correctness depends on moving the flow to a new port so delayed old packets do not poison AO validation; `test_adjust_seqs()` only edits visible TCP repair state fields, so understanding which fields drive rollover handling is central.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/setsockopt-closed.c`
- Purpose: exhaustive negative/edge-case coverage for TCP-AO `setsockopt()`/`getsockopt()` behavior on closed or unconnected sockets, including structure sizing, validation, duplicate detection, filters, and optmem limits.
- Important symbols/config: `FILTER_TEST_NKEYS = 16`; `prepare_defs()` builds per-command default sockets and structs for `TCP_AO_ADD_KEY`, `TCP_AO_DEL_KEY`, `TCP_AO_INFO`, and `TCP_AO_GET_KEYS`; `__setsockopt_checked()` centralizes expected errno checking and post-success verification.
- Coverage areas: `extend_tests()` checks undersized/oversized buffers and null pointers; `test_einval_*()` enumerates invalid fields, flags, prefixes, VRF handling, listen-socket restrictions, and unsupported combinations; `duplicate_tests()` exercises key identity collisions.
- Filter testing: `prepare_test_keys()` installs many keys with varying `sndid`/`rcvid`/addr/current/rnext properties; `filter_tests()` validates `TCP_AO_GET_KEYS` filtering by address, IDs, `is_current`, `is_rnext`, and `nkeys` truncation semantics.
- Integration/dependencies: uses many `aolib` helpers (`test_prepare_def_key`, `test_verify_socket_key`, `test_set_md5`, `test_get_optmem`, etc.) and kernel ABI constants like `TCP_AO_KEYF_IFINDEX` and `KERNEL_TCP_AO_KEY_SZ_ROUND_UP`.
- Risks/study notes: this file is effectively ABI conformance documentation; several assertions depend on kernel-side normalization and on global `optmem_max`, so environment drift or concurrent tests can change outcomes.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/unsigned-md5.c`
- Purpose: matrix test for interactions among unsigned TCP, TCP-MD5, and TCP-AO, including mixed server/client policy, counter effects, refusal modes, pre/post installation restrictions, and VRF/l3index cases.
- Important symbols/config: shared passwords `md5_password` and `ao_password`; `sk_pair` is a cross-thread error channel; `setup_vrfs()` creates `"ksft-vrf"` with ifindex `200` and table `42` when `CONFIG_NET_VRF` exists.
- Server side: `try_accept()` configures listen sockets with optional MD5/AO/AO_REQUIRED, waits via `test_skpair_wait_poll()`, then validates accept success or timeout/key-reject plus netstat/per-socket counters.
- Client side: `try_connect()` configures outbound sockets, optionally binds specific source addresses, and validates `connect()` success, timeout, refusal, or `EKEYREJECTED`; `open_add()`/`try_to_add()`/`try_to_preadd()` exercise restrictions on mixing MD5 and AO keys before and after connection establishment.
- VRF/l3index focus: `client_vrf_tests()` encodes a large compatibility matrix for MD5 and AO keys with no l3index, l3index `0`, and l3index `N`; comments describe expected rejection/allow rules.
- Risks/study notes: this is a dense policy test rather than a traffic test; interpretation hinges on the exact address chosen (`this_ip_addr`, `client2`, `client3`) and whether failure is expected from peer policy, local `setsockopt()`, or connect-time handshake outcome.

## `sources/bpf-next/tools/testing/selftests/net/tcp_ecmp_failover.sh`
- Purpose: shell selftest for TCP flow failover between equal-cost routes after carrier loss on the active path.
- Important configuration: dual veth ECMP topology between `client` and `server` namespaces; loopback dummy addresses on both ends; client disables route-refresh interference via `net.ipv4.tcp_retries1=100` and enables `ignore_routes_with_linkdown=1` on both IPv4 and IPv6 interfaces.
- Flow: `setup_server()`/`setup_client()` create per-side ECMP routes; `tcp_ecmp_failover()` runs `socat` sender/receiver, captures traffic with `tcpdump`, infers the initially chosen ECMP leg from packet counts, then brings down the server-side peer device and checks that subsequent traffic appears on the surviving path.
- Dependencies: sources `forwarding/lib.sh`; requires `socat` and `tcpdump`; uses helper functions such as `setup_ns`, `tcpdump_start/stop/show/cleanup`, and `log_test`.
- Integration role: validates route-cache invalidation plus `RTNH_F_LINKDOWN` behavior under live TCP traffic for both IPv4 and IPv6.
- Risks/study notes: uses sleeps for listener readiness and traffic accumulation, so timing is heuristic; pass/fail is based on a packet-count threshold (`pkts >= 1000`) rather than deeper socket-state inspection.

## `sources/bpf-next/tools/testing/selftests/net/tcp_fastopen_backup_key.c`
- Purpose: stress-tests TCP Fast Open key rotation across a `SO_REUSEPORT` listener set, verifying that backup-key and primary-key swaps do not cause passive cookie failures.
- Important symbols/config: `N_LISTEN = 10`, `PROC_FASTOPEN_KEY`, `KEY_LENGTH = 16`; options select IPv4/IPv6 (`-4/-6`), procfs vs `TCP_FASTOPEN_KEY` sockopt (`-s`), and key rotation (`-r`, doubles `key_len` to allow primary+backup key material).
- Key operations: `get_keys()`/`set_keys()` read or write either procfs or sockopt format; `rotate_key()` first installs a new backup key on each listener, then swaps backup/primary on subsequent iterations.
- Traffic loop: `build_rcv_fd()` creates `N_LISTEN` TFO-enabled listeners with shared port and randomized keys; `connect_and_send()` sends one byte with `MSG_FASTOPEN`; `run_one_test()` epolls listeners/accepted sockets, optionally rotates one listener every `key_rotate_interval`, and repeats `10000` times.
- Dependencies: standalone kselftest-style C program using epoll and standard TCP APIs; wrapper script checks `TcpExtTCPFastOpenPassiveFail`.
- Risks/study notes: state is global (`do_sockopt`, `do_rotate`, `proc_fd`, `rcv_fds`); listener rotation is incremental across sockets, intentionally modeling partial rollout rather than atomic rotation.

## `sources/bpf-next/tools/testing/selftests/net/tcp_fastopen_backup_key.sh`
- Purpose: namespace wrapper around `tcp_fastopen_backup_key` that runs IPv4/IPv6, procfs/sockopt, and rotation/non-rotation variants while checking kernel TFO failure stats.
- Important configuration: creates one netns with loopback up and `net.ipv4.tcp_fastopen=3`; flushes `ip tcp_metrics` before each run so stale cookies do not contaminate later cases.
- Flow: `do_test()` runs the binary inside the namespace, then reads `TcpExtTCPFastOpenPassiveFail` via `nstat -az`; the script executes 16 combinations (`-4/-6`, `-s`, `-r`, `-sr`) multiple times.
- Dependencies: requires the compiled `./tcp_fastopen_backup_key`, `ip`, `nstat`, and namespace support.
- Integration role: supplies the actual pass/fail criterion absent from the C binary: passive TFO failures must remain zero.
- Risks/study notes: the binary prints its own PASS but the authoritative check is the post-run counter; repeated runs are intentional to catch stale-cookie/key-rotation regressions.

## `sources/bpf-next/tools/testing/selftests/net/tcp_inq.c`
- Purpose: minimal example/selftest for `TCP_INQ` and `TCP_CM_INQ`, verifying that the ancillary data reports unread bytes remaining in the receive queue.
- Important symbols/config: defaults to IPv6 loopback and port `4974`; `BUF_SIZE = 8192`, `CMSG_SIZE = 32`; `setup_loopback_addr()` populates AF_INET or AF_INET6 loopback addresses.
- Flow: a server thread accepts one connection, sends `BUF_SIZE` bytes, sleeps one second before FIN to avoid the documented off-by-one effect around FIN, and closes; the client enables `TCP_INQ`, receives half the payload with `recvmsg()`, extracts the `TCP_CM_INQ` cmsg, and expects the remainder size.
- Dependencies: pthreads plus `error(3)`-style fatal exits; uses fallback definitions for `TCP_INQ`/`TCP_CM_INQ`.
- Integration role: more example-like than exhaustive; it demonstrates the control message contract and verifies kernel/userspace header availability.
- Risks/study notes: the server uses `struct sockaddr_in` in `accept()` even when `family` is IPv6, which is harmless here because peer address contents are unused but not a generic pattern to copy.

## `sources/bpf-next/tools/testing/selftests/net/tcp_mmap.c`
- Purpose: large reference/selftest for TCP receive-side `mmap()`/`TCP_ZEROCOPY_RECEIVE`, optional sender `SO_ZEROCOPY`, throughput measurement, and optional integrity/hash verification.
- Important symbols/config: `FILE_SZ = 1ULL << 35`; runtime knobs include `-s` server mode, `-z` zero-copy, `-M` `TCP_MAXSEG`, `-C` chunk size, `-a` mapping alignment, `-P` pacing, `-i` SHA-256 integrity, and buffer sizes via `-r/-w`.
- Receive path: `child_thread()` optionally maps receive pages from the socket, repeatedly calls `getsockopt(TCP_ZEROCOPY_RECEIVE)`, handles `recv_skip_hint` fallbacks via `read()`, optionally hashes/XORs payload, and reports throughput plus CPU usage; non-zero-copy mode just reads into a large anonymous mapping.
- Memory/layout helpers: `mmap_large_buffer()` prefers `MAP_HUGETLB` and falls back to populated anonymous memory; `default_huge_page_size()` derives hugepage alignment from `/proc/meminfo`.
- Send path: client mode streams up to `FILE_SZ`, optionally randomizes and hashes content, and appends the SHA-256 digest for receiver verification; server mode listens and spawns detached receiver threads.
- Risks/study notes: heavily performance-oriented and environment-sensitive; comments note loopback-specific MSS/MTU tuning and that sender `MSG_ZEROCOPY` on loopback still copies; includes OpenSSL dependency (`EVP_*`, `SHA256_DIGEST_LENGTH`) and Linux-specific `struct tcp_zerocopy_receive`.

## `sources/bpf-next/tools/testing/selftests/net/tcp_port_share.c`
- Purpose: kselftest-harness coverage for TCP bind bucket / ephemeral port reuse behavior after blocking and disconnect scenarios.
- Important symbols/config: fixed `DST_PORT = 30000`, `SRC_PORT = 40000`; `FIXTURE_VARIANT`s cover IPv4 and IPv6 with multiple source/bind addresses; `FIXTURE_SETUP` unshares a netns, brings up loopback, assigns IPv6 addresses, and shrinks `ip_local_port_range` to a single port.
- Helpers: `disconnect()` uses `connect(AF_UNSPEC)`; `getsockname_port()` abstracts IPv4/IPv6 local port extraction; `make_inet_addr()` formats both sockaddr contents and printable strings.
- Tests: `can_reuse_port_after_bind_and_close` proves a blocked ephemeral port becomes reusable once the blocking bind socket closes; `port_block_after_disconnect` verifies that an auto-bound port remains blocked after disconnect plus explicit bind on the same socket.
- Dependencies: `kselftest_harness.h` macros (`FIXTURE`, `TEST_F`, `ASSERT_*`, `EXPECT_*`), `IP_BIND_ADDRESS_NO_PORT`, and shelling out to `ip` via `system()` inside setup.
- Risks/study notes: setup configures only IPv6 loopback aliases explicitly, but IPv4 tests rely on 127/8 loopback behavior; the tests are narrowly scoped to kernel port-sharing semantics, not general TCP reconnect behavior.

## `sources/bpf-next/tools/testing/selftests/net/test_bpf.sh`
- Purpose: smoke test for the `test_bpf` kernel module load/unload path.
- Important flow: attempts `modprobe -q test_bpf`, immediately removes it with `modprobe -q -r test_bpf`, and prints `test_bpf: ok` on success.
- Dependencies: requires `/sbin/modprobe` and the module to be available in the running kernel/module tree.
- Integration role: this is a pure presence/loadability check, not a functional BPF datapath test.
- Risks/study notes: failure conflates “module missing,” “load failed,” and “remove failed” into a single `[FAIL]`; no namespace or kselftest helper usage.

## `sources/bpf-next/tools/testing/selftests/net/test_bridge_backup_port.sh`
- Purpose: shell regression suite for bridge backup-port and backup-nexthop-ID forwarding with VXLAN-backed failover.
- Important topology/config: two switch namespaces (`sw1`, `sw2`) with bridges, VLAN-aware VXLAN `vx0`, dummy `swp1`, underlay veth, and routed loopbacks; tests cover `backup_port`, `backup_nhid`, invalid `backup_nhid`, ping-based bidirectional failover, and a torture loop.
- Core helpers: `tc_check_packets()` reads packet counters through `tc -j -s ... | jq`; `bridge_link_check()` inspects bridge port state JSON; `run_cmd()`/`log_test()` implement the result harness.
- Integration role: validates how bridge FDB forwarding redirects from a failed physical port to VXLAN, and whether traffic uses configured FDB nexthops vs standard VXLAN FDB entries.
- ABI/config dependencies: requires root plus `ip`, `bridge`, `tc`, `mausezahn`, `jq`, and iproute2 support for `backup_nhid`; relies on `lib.sh` helpers such as `setup_ns`, `busywait`, and cleanup.
- Risks/study notes: many checks are packet-counter based rather than end-to-end payload validation; invalid-nexthop cases explicitly assert host stability by observing VXLAN TX drops instead of remote receipt.

## `sources/bpf-next/tools/testing/selftests/net/test_bridge_neigh_suppress.sh`
- Purpose: shell regression suite for bridge/VXLAN neighbor suppression, including per-port and per-VLAN ARP/ND suppression and unicast ARP/NS cases.
- Important topology/config: host namespaces `h1`/`h2` connected to bridge namespaces `sw1`/`sw2`; `br0` carries VLANs 10 and 20, with VXLAN `vx0` using VLAN tunnel mappings `10010`/`10020`.
- Test structure: `neigh_suppress_arp*` and `neigh_suppress_ns*` verify suppression only after both FDB and SVI neighbor entries exist; `neigh_suppress_uc_arp*` and `neigh_suppress_uc_ns*` use `mausezahn` plus `tc` filters to verify unicast request/reply behavior; `neigh_vlan_suppress_*` tests interplay between port-wide and per-VLAN suppress knobs.
- Dependencies: `lib.sh`, root, `ip`, `bridge`, `tc`, `arping`, `ndisc6`, `jq`, `mausezahn`, and iproute2 support for `neigh_vlan_suppress`.
- Integration role: exercises bridge control-plane suppression logic against both IPv4 ARP and IPv6 Neighbor Discovery, using actual host stacks rather than synthetic packet-only checks.
- Risks/study notes: suppression decisions depend on multiple tables being populated consistently (FDB plus neighbor entry plus VLAN mapping); several pass conditions rely on tools’ exit codes (`arping`, `ndisc6`) and sampled packet counters, so timing or tool behavior changes could affect results.

## `sources/bpf-next/tools/testing/selftests/net/test_ingress_egress_chaining.sh`
- Purpose: simple root-only shell test for tc chaining from ingress redirect to egress and back into ingress across two veth pairs and one netns.
- Important configuration: requires modules `act_mirred`, `cls_flower`, `sch_ingress`; creates two veth pairs, puts one peer in a namespace, and installs ingress qdiscs on `veth1`/`veth2` plus a `clsact` egress rule on `peer1`.
- Flow: ingress filters redirect all traffic between `veth1` and `veth2`; an egress filter on `peer1` redirects packets to `veth1` ingress, bypassing the normal veth pipe; `udpgso_bench_rx` and `udpgso_bench_tx` then run TCP traffic to validate the chain.
- Dependencies: compiled `./udpgso_bench_rx` and `./udpgso_bench_tx`, `tc`, `ip`, module metadata via `modinfo`, and namespace support.
- Integration role: validates specific tc mirroring/redirection path composition rather than generic routing or bridge behavior.
- Risks/study notes: module check failure message always says “Need act_mirred module” even for other modules; cleanup kills all `udpgso_bench_rx` globally, which is coarse.

## `sources/bpf-next/tools/testing/selftests/net/test_neigh.sh`
- Purpose: shell test for the `extern_valid` neighbor flag in both IPv4 ARP and IPv6 ND tables, including lifecycle and garbage-collection behavior.
- Important setup: two namespaces with a single veth pair, IPv4 and IPv6 addresses, and `keep_addr_on_down=1`; tests require `jq` and iproute2 support for `extern_valid`.
- Coverage: `extern_valid_common()` checks add/replace validation, incompatibility with invalid NUD state and initial `use`, persistence across `REACHABLE` and back to `STALE`, flush-on-admin-down but not carrier-loss, and survival across forced and periodic garbage collection while non-`extern_valid` stale peers are reclaimed.
- Dependencies/integration: relies on `lib.sh` harness helpers (`setup_ns`, `cleanup_all_ns`, `check_err`, `check_fail`, `log_test`), `ip ntable` JSON introspection, and dynamic tuning of global neighbor table thresholds.
- Risks/study notes: modifies global neighbor table GC thresholds and timers in the initial namespace, then restores them; because those are global kernel resources, concurrent tests could interfere. Timing is derived from `delay_probe`, `retrans`, `base_reachable`, and `gc_stale`, so slow systems can affect stability.

## `sources/bpf-next/tools/testing/selftests/net/test_so_rcv.sh`
- Purpose: wrapper script that validates ancillary receive metadata handling for `SO_RCVPRIORITY` and `SO_RCVMARK` over IPv4 and IPv6.
- Important configuration: tests map to listener/sender args `-P 2` and `-M 3`; uses loopback hosts `127.0.0.1` and `::1` on port `1234`.
- Flow: creates one namespace, launches `./so_rcv_listener`, sends one message via `./cmsg_sender`, waits for listener exit, and counts total/failed tests.
- Dependencies: `lib.sh` for `setup_ns`/`cleanup_ns`, compiled helper binaries `so_rcv_listener` and `cmsg_sender`, and kselftest exit codes `KSFT_FAIL` / `KSFT_PASS`.
- Integration role: shell harness only; correctness is delegated to the helper binaries’ exit codes.
- Risks/study notes: uses a fixed `sleep 0.5` for listener readiness; if sender fails, the listener is killed and that case counts as failed without deeper diagnostics.

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_fdb_changelink.sh`
- Purpose: regression script for VXLAN default-remote/FDB behavior across `ip link set`, including multicast group membership updates when remote changes.
- Important tests: `test_set_remote()` appends two all-zero FDB default remotes, changes `remote` with `ip link set`, and asserts both remotes still exist; `test_change_mc_remote()` creates a VXLAN device with multicast remote and checks IGMP membership transitions for MC->MC and MC->UC remote changes.
- Helpers: `check_remotes()` counts zero-MAC FDB entries; `fmt_remote()` chooses `group` vs `remote` syntax; `check_membership()` parses `netstat -n --groups` output for expected memberships.
- Dependencies: sources `lib.sh`, uses helper wrappers like `adf_ip_link_add`, `adf_ip_link_set_up`, `tests_run`, and `defer_scopes_cleanup`; requires `bridge`, `ip`, and `netstat` for multicast membership test.
- Integration role: verifies changelink semantics for VXLAN control-plane state, not data-plane packet forwarding.
- Risks/study notes: multicast membership parsing is string-based and interface-name specific; the FDB remote test only checks entry count, not full entry contents.
