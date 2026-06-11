## `sources/bpf-next/tools/testing/selftests/net/pmtu.sh`
- Purpose and role: large kselftest shell harness for PMTU behavior across plain routed paths, policy routing, multipath, tunnels (`vxlan`, `geneve`, `fou`, `gue`, `ipip`, `sit`, `ip6tnl`, `vti/vti6`), bridges, and OVS. The `tests` table is the manifest; `run_test()`/`run_test_nh()` execute each case, optionally rerunning with nexthop objects.
- Important symbols and dependencies: topology constants (`prefix4`, `prefix6`, segment ids, `routes`, `nexthops`, `routes_nh`), setup helpers (`setup_namespaces`, `setup_routing[_old|_new]`, tunnel/bridge/OVS/XFRM builders), inspection helpers (`route_get_dst_pmtu_from_exception`, `link_get_mtu`, `mtu_parse`), validation (`check_pmtu_value`). Relies heavily on `lib.sh`, `ip`, `ping`/`ping6`, `tc`, `tcpdump`, `ovs-vsctl`, local `openvswitch/ovs-dpctl.py`, `socat`, `nettest`, kernel modules `fou`/`fou6`, and root privileges.
- Risks and study notes: state is global and cleanup-sensitive (`tcpdump_pids`, `nettest_pids`, `tmpoutfile`, namespace vars); failures can stem from missing kernel features/tools rather than logic. Coverage is broad but shell-parsed data is fragile (`mtu_parse`, whitespace-tokenized config tables). Study `setup()` dispatch plus the core generic test families (`test_pmtu_ipvX`, `test_pmtu_ipvX_over_*`, VTI tests, list/flush/cleanup/route-change tests) before the wrappers.

## `sources/bpf-next/tools/testing/selftests/net/ppp/Makefile`
- Purpose and role: declares PPP selftests for kselftest packaging and install/stage behavior; `TEST_PROGS` are executable tests and `TEST_FILES` are runtime assets.
- Important symbols and dependencies: `top_srcdir`, `TEST_PROGS` (`ppp_async.sh`, `pppoe.sh`), `TEST_FILES` (`ppp_common.sh`, `pppoe-server-options`), and inclusion of `../../lib.mk`.
- Risks and study notes: minimal build logic; correctness depends on `lib.mk` conventions and on runtime assets being preserved alongside scripts.

## `sources/bpf-next/tools/testing/selftests/net/ppp/ppp_async.sh`
- Purpose and role: end-to-end async PPP test over a virtual serial link built from `socat` PTYs, then validated via shared connectivity logic in `ppp_common.sh`.
- Important symbols and dependencies: temp PTY directory (`TTY_DIR`, `TTY_SERVER`, `TTY_CLIENT`), `cleanup()`, `ppp_common_init`, `modprobe -q ppp_async`, background `socat`, server/client `pppd` invocations, `ppp_test_connectivity`, `log_test`.
- Risks and study notes: depends on PTY creation timing (`slowwait`), `pppd` behavior in namespaces, and cleanup of the background `socat`. This is mostly orchestration; the substantive assertions live in `ppp_common.sh`.

## `sources/bpf-next/tools/testing/selftests/net/ppp/ppp_common.sh`
- Purpose and role: shared PPP helper layer for both async PPP and PPPoE tests; centralizes environment checks, namespace setup, and post-link validation.
- Important symbols and dependencies: `IP_SERVER`/`IP_CLIENT`, `ppp_common_init()` requiring `socat`, `pppd`, `iperf3`, root, and `setup_ns`; `ppp_check_addr()` waits for `ppp0`; `ppp_test_connectivity()` runs ping plus `iperf3`. Depends on `../lib.sh` helpers like `require_command`, `slowwait`, `check_err`, `wait_local_port_listen`.
- Risks and study notes: assumes interface name `ppp0` and IPv4-only connectivity checks. Good entry point for understanding how PPP link bring-up is judged “ready” in these tests.

## `sources/bpf-next/tools/testing/selftests/net/ppp/pppoe.sh`
- Purpose and role: PPPoE selftest using a veth pair between server/client namespaces, `pppoe-server`, `pppd`, and the shared PPP connectivity checks.
- Important symbols and dependencies: `VETH_SERVER`/`VETH_CLIENT`, `PPPOE_LOG`, `require_command pppoe-server`, `modprobe -q pppoe`, runtime discovery of `pppoe.so`, server startup with `pppoe-server ... -g "$PPPOE_PLUGIN"`, client startup with `pppd ... plugin "$PPPOE_PLUGIN" nic-"$VETH_CLIENT"`.
- Risks and study notes: plugin path resolution is distro-sensitive; the script explicitly notes older `pppoe-server` versions may ignore `-g`. Failure triage is aided by the `/dev/log` capture and log dump on test failure.

## `sources/bpf-next/tools/testing/selftests/net/proc_net_pktgen.c`
- Purpose and role: kselftest-harness coverage for `/proc/net/pktgen` command parsing and basic control semantics, not packet generation throughput.
- Important symbols and dependencies: fixture opens `pgctrl`, `kpktgend_0`, and dynamically registers `lo@0`; constants enumerate valid/invalid control, thread, and device commands; tests assert exact `write()` lengths or `errno` (`EINVAL`, `E2BIG`, `EOPNOTSUPP`).
- Risks and study notes: tightly coupled to pktgen procfs parser behavior and kernel config/module availability (`modprobe pktgen`). The interesting ABI surface is “what textual writes are accepted and how partial strings behave,” especially trailing-`'\0'` vs non-terminated command writes.

## `sources/bpf-next/tools/testing/selftests/net/psock_fanout.c`
- Purpose and role: packet socket fanout regression test covering control-plane validation and data-path distribution for multiple `PACKET_FANOUT_*` modes.
- Important symbols and dependencies: `sock_fanout_open()`, `sock_fanout_set_cbpf()`, `sock_fanout_set_ebpf()`, RX ring helpers, control tests (`test_unbound_fanout`, `test_control_*`, `test_unique_fanout_group_ids`), and `test_datapath()` with expected queue counts. Depends on `psock_lib.h`, raw packet sockets, loopback, BPF syscall, and optional `cfg_max_num_members` behavior.
- Risks and study notes: counts are deliberately exact and can be brittle around hashing collisions, hence retry logic with alternate ports. Study `test_datapath()` first; it shows how control options change observed queue occupancy.

## `sources/bpf-next/tools/testing/selftests/net/psock_lib.h`
- Purpose and role: common helper header for packet-socket tests, mainly a classic BPF filter plus deterministic UDP loopback traffic generation.
- Important symbols and dependencies: traffic constants (`DATA_LEN`, `DATA_CHAR`, `PORT_BASE`), `pair_udp_setfilter()` attaches a classic socket filter matching the crafted traffic, `pair_udp_open()`, `pair_udp_send_char()`, `pair_udp_send()`, `pair_udp_close()`.
- Risks and study notes: helpers `exit(1)` on failure, so callers treat them as fatal infrastructure. The BPF filter comments are valuable because later tests assume exact offsets/lengths derived here.

## `sources/bpf-next/tools/testing/selftests/net/psock_snd.c`
- Purpose and role: packet-socket transmit regression test exercising raw vs datagram packet sockets, virtio headers, checksum offload metadata, GSO, VLAN insertion, truncation, and qdisc bypass.
- Important symbols and dependencies: config flags (`cfg_use_*`), packet builders (`build_vnet_header`, `build_eth_header`, `build_ipv4_header`, `build_udp_header`, `build_packet`), sender/receiver/sniffer pipeline (`do_tx`, `setup_rx`, `setup_sniffer`, `run_test`), option parsing constraints in `parse_opts()`. Depends on PF_PACKET/PF_INET sockets and loopback sysctl/address setup in `main()`.
- Risks and study notes: many cases test kernel validation paths rather than successful delivery; truncation and bad checksum-offset modes are expected failures. The data plane is intentionally synthetic and only IPv4/UDP over loopback is covered.

## `sources/bpf-next/tools/testing/selftests/net/psock_snd.sh`
- Purpose and role: shell driver that runs `psock_snd` under `in_netns.sh` through a curated matrix of functional and boundary cases.
- Important symbols and dependencies: computed MTU/MSS constants, positive cases (`-d`, `-b`, `-q`, `-V`, `-v`, `-c`) and negative cases wrapped as `(! cmd)` for expected failure, plus GSO size boundary checks.
- Risks and study notes: this script documents intended success/failure semantics better than the C file alone. It is not exhaustive; it samples representative combinations rather than a full cross-product.

## `sources/bpf-next/tools/testing/selftests/net/psock_tpacket.c`
- Purpose and role: regression/behavior test for `TPACKET_V1/V2/V3` RX/TX rings, including mmap layout walking, status transitions, and basic payload verification.
- Important symbols and dependencies: `struct ring`, `setup_ring`, `mmap_ring`, `bind_ring`, RX/TX walkers (`walk_v1_v2_rx`, `walk_tx`, `walk_v3_rx`), version-specific status helpers, and V3 block checks (`__v3_test_block_seq_num`, `__v3_test_block_len`). Uses `psock_lib.h` traffic helpers and `kselftest.h`.
- Risks and study notes: extremely ABI-sensitive to tpacket header layouts and status bits; V1 is skipped when user/kernel bit widths differ. The code is a strong reference for how userspace is expected to consume RX/TX rings correctly.

## `sources/bpf-next/tools/testing/selftests/net/rds/Makefile`
- Purpose and role: stages the RDS test suite and generates an `include.sh` file at build time that records the build directory.
- Important symbols and dependencies: `all` target emitting `mk_build_dir=...`, `TEST_PROGS := run.sh`, `TEST_FILES` (`include.sh`, `settings`, `test.py`), `EXTRA_CLEAN`, and `../../lib.mk`.
- Risks and study notes: unusual compared with simpler selftest makefiles because runtime needs to rediscover the original kernel build tree.

## `sources/bpf-next/tools/testing/selftests/net/rds/config.sh`
- Purpose and role: helper for mutating kernel `.config` to meet RDS selftest prerequisites and optionally enable focused gcov coverage for `net/rds`.
- Important symbols and dependencies: option parsing for `-g` and `-c`, repeated `scripts/config` calls enabling `CONFIG_RDS`, `CONFIG_RDS_TCP`, `CONFIG_NET_NS`, `CONFIG_VETH`, `CONFIG_NET_SCH_NETEM`, disabling modules, and toggling `CONFIG_GCOV_KERNEL`/`GCOV_PROFILE_RDS`.
- Risks and study notes: assumes invocation from a kernel source tree with `scripts/config`; it mutates config state directly and does not build. The test suite expects these exact config decisions later in `run.sh`.

## `sources/bpf-next/tools/testing/selftests/net/rds/run.sh`
- Purpose and role: top-level RDS test runner that validates environment/config, invokes the Python workload under `strace`, captures `dmesg`, and optionally exports gcov coverage.
- Important symbols and dependencies: build-tree discovery via generated `include.sh`, config validation helpers (`check_conf_enabled`, `check_conf_disabled`, `check_gcov_conf`), tool checks (`strace`, `tcpdump`, `python3`, `gcov`), runtime knobs (`LOG_DIR`, `PLOSS`, `PCORRUPT`, `PDUP`), and coverage export from `/sys/kernel/debug/gcov`.
- Risks and study notes: tightly coupled to a full kernel source/build tree, matching `gcov`/`gcc` versions, and root-accessible debugfs gcov state. It is as much an environment harness as a test.

## `sources/bpf-next/tools/testing/selftests/net/rds/test.py`
- Purpose and role: core RDS functional test that creates two network namespaces, forces TCP transport instead of loopback transport, exchanges many `AF_RDS` datagrams, exercises RDS getsockopt info paths, and validates end-to-end integrity via rolling hashes.
- Important symbols and dependencies: `netns_socket()` uses `setns()` + `socket.send_fds()` to create sockets inside namespaces; namespace/veth setup via imported `ip()` helper; optional packet loss/corruption/duplication via `tc netem`; send/receive loop with nonblocking sockets + `epoll`; `send_hashes`/`recv_hashes` final integrity check.
- Risks and study notes: very environment-dependent (`AF_RDS`, namespaces, `tcpdump`, `tc`, `sysctl`, Python 3.9+). The hash-based validation tolerates reordered progress but not data corruption/loss beyond what RDS/TCP should recover.

## `sources/bpf-next/tools/testing/selftests/net/reuseaddr_conflict.c`
- Purpose and role: focused regression test for mixed IPv4/IPv6 `SO_REUSEADDR` port binding behavior on the same port.
- Important symbols and dependencies: `open_port(ipv6, any)` sets `SO_REUSEADDR`, optionally `IPV6_V6ONLY`, binds to specific or wildcard addresses, and for specific-address sockets calls `listen()`. `main()` encodes the expected failure/success sequence.
- Risks and study notes: the comments mention “reuseport” in error text, but the actual option under test is `SO_REUSEADDR`; keep that mismatch in mind when reading failures. Scope is narrow and intentionally sequence-sensitive.

## `sources/bpf-next/tools/testing/selftests/net/reuseaddr_ports_exhausted.c`
- Purpose and role: kselftest-harness coverage for connect-time autobind behavior when ephemeral ports are exhausted, specifically the reuse rules around `SO_REUSEADDR`/`SO_REUSEPORT`.
- Important symbols and dependencies: `struct reuse_opts`, reusable vs unreusable matrices, `bind_port()` which binds `127.0.0.1:0`, and three tests covering unreusable pairs, same-EUID reusable pairs, and different-EUID behavior with later `listen()` checks.
- Risks and study notes: correctness depends on the surrounding namespace/sysctl setup that collapses the ephemeral range to a single port. The reusable/unreusable tables are the real spec encoded in the test.

## `sources/bpf-next/tools/testing/selftests/net/reuseaddr_ports_exhausted.sh`
- Purpose and role: namespace wrapper for `reuseaddr_ports_exhausted` that forces a single ephemeral port and enables `ip_autobind_reuse`.
- Important symbols and dependencies: `NETNS`, `setup()` configuring loopback and sysctls `net.ipv4.ip_local_port_range="32768 32768"` and `net.ipv4.ip_autobind_reuse=1`, `do_test()` executing the binary inside the namespace.
- Risks and study notes: this script supplies the essential preconditions; without it, the C test’s bind expectations are meaningless.

## `sources/bpf-next/tools/testing/selftests/net/reuseport_addr_any.c`
- Purpose and role: regression test ensuring a socket bound to a specific address is preferred over `INADDR_ANY`/`in6addr_any` members of the same reuseport group.
- Important symbols and dependencies: `build_rcv_fd()`, `connect_and_send()`, `receive_once()`, and `run_one_test()` which deliberately creates wildcard sockets both before and after the specific-address socket. Covers UDP/TCP for IPv4, IPv6, and IPv4-mapped-IPv6.
- Risks and study notes: selection bugs often depend on creation order, so the “before and after” construction is the key test design detail. Uses epoll only to identify which listener won.

## `sources/bpf-next/tools/testing/selftests/net/reuseport_addr_any.sh`
- Purpose and role: trivial wrapper to run `reuseport_addr_any` inside `in_netns.sh`.
- Important symbols and dependencies: relies entirely on `in_netns.sh` for network namespace isolation and setup.
- Risks and study notes: no assertions here; all semantics live in the C binary.

## `sources/bpf-next/tools/testing/selftests/net/reuseport_bpf.c`
- Purpose and role: broad SO_REUSEPORT BPF selector test suite for CBPF and eBPF across IPv4/IPv6, UDP/TCP, and IPv4-mapped-IPv6.
- Important symbols and dependencies: address constructors, BPF attach helpers (`attach_ebpf`, `attach_cbpf`), group construction (`build_recv_group`), sender path using `MSG_FASTOPEN`, verifier-related memlock constructor/destructor, and edge-case tests (`test_extra_filter`, `test_filter_no_reuseport`, `test_filter_without_bind`). `setup_netns()` isolates loopback-only testing.
- Risks and study notes: depends on BPF syscall support, TCP Fast Open sysctl mutability, and memlock limits. The core behavior check is `test_recv_order()`: port number modulo determines which reuseport member should receive a message.

## `sources/bpf-next/tools/testing/selftests/net/reuseport_bpf_cpu.c`
- Purpose and role: SO_REUSEPORT CBPF test that routes traffic by `SKF_AD_CPU`, verifying loopback packets arrive on the socket indexed by the sending CPU.
- Important symbols and dependencies: per-CPU receiver group, `attach_bpf()` classic filter returning CPU id, `send_from_cpu()` using `sched_setaffinity()`, and `receive_on_cpu()` matching the winning socket index to the CPU id. Covers IPv4/IPv6 and UDP/TCP.
- Risks and study notes: assumes loopback receive CPU matches sending CPU, so scheduler/CPU-topology oddities would matter. This is a topology-sensitive test, not just a socket API test.

## `sources/bpf-next/tools/testing/selftests/net/reuseport_bpf_numa.c`
- Purpose and role: NUMA analogue of the CPU reuseport test, using eBPF and `bpf_get_numa_node_id()` to steer packets to one socket per NUMA node.
- Important symbols and dependencies: `attach_bpf()` loads a tiny eBPF program calling `BPF_FUNC_get_numa_node_id`, `send_from_node()` pins execution via `numa_run_on_node()`, and `receive_on_node()` validates socket index == node id. Uses libnuma and skips when NUMA is unavailable.
- Risks and study notes: more environment-sensitive than the CPU test because node numbering can be sparse and it checks `numa_nodes_ptr` membership. Good reference for BPF reuseport selection based on NUMA locality.

## `sources/bpf-next/tools/testing/selftests/net/reuseport_dualstack.c`
- Purpose and role: regression test for dual-stack SO_REUSEPORT selection: when AF_INET and AF_INET6 listeners coexist on equivalent local addresses, IPv4 traffic must prefer AF_INET listeners.
- Important symbols and dependencies: `build_rcv_fd()` creates reuseport groups, `send_from_v4()` sends loopback IPv4 traffic, `test()` receives once and reads `SO_DOMAIN` from the winning socket, `setup_netns()` isolates state.
- Risks and study notes: tests both small and large UDP groups because the kernel has different lookup paths above 10 sockets. It checks family preference only, not load-balancing distribution within a family.

## `sources/bpf-next/tools/testing/selftests/net/route_hint.sh`
- Purpose and role: shell regression test for the directed-broadcast route hint mechanism, using interface broadcast traffic and `lnstat` counters as the observable.
- Important symbols and dependencies: namespace/veth setup in `setup()`, GRO/NAPI tuning on the server side, `directed_bcast_hint_test()` measuring `.in_brd` before/after a `mausezahn` TCP broadcast blast, and tool checks for `mausezahn`, `jq`, `bc`.
- Risks and study notes: threshold-based assertion (`in_brd` delta must stay under 100) is indirect and somewhat performance-sensitive. Requires several niche user-space tools.

## `sources/bpf-next/tools/testing/selftests/net/route_localnet.sh`
- Purpose and role: simple shell checks around `route_localnet=1`, specifically validating ping still works when `arp_announce=2` and `arp_ignore=3`.
- Important symbols and dependencies: ad hoc namespace/veth setup, deletion/recreation of the local `127.0.0.0/8` route, loopback-like addresses on veth, and two test functions `run_arp_announce_test()` / `run_arp_ignore_test()`.
- Risks and study notes: this is lighter-weight than most selftests here; it reports “ok/failed” but does not use kselftest result helpers. Cleanup restores the global local route, so interruption could leave host state altered.

## `sources/bpf-next/tools/testing/selftests/net/rps_default_mask.sh`
- Purpose and role: verifies how `net.core.rps_default_mask` is inherited and applied across the initial namespace, child namespaces, and newly created devices.
- Important symbols and dependencies: saved `INITIAL_RPS_DEFAULT_MASK`, `setup()`/`cleanup()`, `chk_rps()` comparing `/sys/class/net/.../rps_cpus`, and a scripted sequence that mutates the sysctl in parent and child namespaces while creating veth pairs.
- Risks and study notes: assumes more than two CPUs and reads mask files numerically after stripping commas, so interpretation depends on kernel mask formatting. It mutates a global sysctl and relies on trap-based restoration.

## `sources/bpf-next/tools/testing/selftests/net/rtnetlink.py`
- Purpose and role: Python kselftest checking rtnetlink multicast-address dump behavior, specifically that at least one interface exposes the IPv4 all-hosts multicast address.
- Important symbols and dependencies: `RtnlAddrFamily` from `lib.py`, `dump_mcaddr_check()` calling `getmulticast(..., dump=True)`, and `ksft_run`/`ksft_ge`/`ksft_exit` wrappers.
- Risks and study notes: narrow API-level assertion, but useful as a sanity check for multicast address dump wiring. The expected observable is minimal: loopback should be sufficient.
