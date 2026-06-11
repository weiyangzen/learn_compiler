## `sources/bpf-next/tools/testing/selftests/nci/Makefile`
Build glue for the NCI selftest. `TEST_GEN_PROGS := nci_dev` registers one compiled test binary, `CFLAGS` forces warnings and `-Wl,-no-as-needed`, and `LDFLAGS += -lpthread` matches the test’s thread-based device emulation. It depends on `../lib.mk` for kselftest build rules; ABI-wise this is only a harness entrypoint, but linker flag choices matter because the test uses pthreads and generic-netlink symbols indirectly.

## `sources/bpf-next/tools/testing/selftests/nci/nci_dev.c`
End-to-end kselftest for Linux NFC/NCI userspace interfaces against `/dev/virtual_nci` and generic netlink. Key pieces are the raw NCI byte-sequence fixtures, netlink helpers (`create_nl_socket`, `send_cmd_mt_nla`, `get_family_id`, `send_cmd_with_idx`), the `FIXTURE(NCI)` with NCI 1.0 vs 2.0 variants, and thread routines that emulate device-side NCI responses during `DEV_UP`, polling, activation, tag reads, and `DEV_DOWN`. Dependencies are kernel headers (`linux/nfc.h`, `linux/genetlink.h`), kselftest harness, generic-netlink control family, AF_NFC raw sockets, and the virtual driver node. Integration role is strong: it validates that netlink control paths, AF_NFC socket behavior, and NCI protocol framing line up across init/deinit, target discovery, ISO14443 tag activation, and T4T reads. Risks/study notes: parsing of nested netlink attrs is manual and brittle, tests assume exact byte ordering and synchronous behavior from the virtual device, and coverage is heavily protocol-scripted rather than fuzzed.

## `sources/bpf-next/tools/testing/selftests/net/Makefile`
Top-level build manifest for the networking selftests. It classifies shell/python scripts (`TEST_PROGS`), generated helper binaries (`TEST_GEN_FILES`, `TEST_GEN_PROGS`), YNL-generated artifacts, and BPF object compilation via `bpf.mk`; it also injects headers from `usr/include` and `../`. Integration role is high because this file defines what gets built/run and links per-target extras like `-lcap`, `-lnuma`, `-lpthread`, and `-lcrypto`. Study notes: ordering matters for YNL includes and `bpf.mk`; if a test silently disappears, this manifest is the first place to check.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/Makefile`
Build file for AF_UNIX-specific net selftests. It imports compiler capability helpers from `scripts/Makefile.compiler`, adds kernel-header include paths and an optional `-Wflex-array-member-not-at-end`, and registers several generated tests such as `diag_uid`, `msg_oob`, and `unix_connreset`. Integration is limited to the AF_UNIX subset, but warnings and `../../lib.mk` determine reproducible selftest builds.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/diag_uid.c`
Tests `NETLINK_SOCK_DIAG` UNIX socket diagnostics returning `UNIX_DIAG_UID`. The fixture creates one UNIX stream socket, captures its inode and `SO_COOKIE`, then `send_request()` issues a `SOCK_DIAG_BY_FAMILY` query and `render_response()` asserts `UNIX_DIAG_UID == getuid()`. Dependencies are sock_diag/unix_diag rtnetlink APIs and kselftest variants, including a `CLONE_NEWUSER` case to verify behavior under user namespaces. Risk is mostly in assuming a single response message and exact attr layout; it is a focused ABI test for uid reporting, not a broad diag dump validator.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/msg_oob.c`
Large behavioral matrix for AF_UNIX vs TCP out-of-band semantics. The fixture builds both a UNIX socketpair and a loopback TCP connection, then helper routines compare `send/recv(MSG_OOB)`, `SIGURG`, `EPOLLPRI`, `SIOCATMARK`, `SO_OOBINLINE`, and reset behavior under peek/non-peek variants. Integration role is as a conformance/regression oracle: AF_UNIX behavior is continuously compared to TCP, with `tcp_compliant` selectively disabled where Linux intentionally diverges. Study notes: many comments explicitly document expected divergences; this file is valuable as executable spec for obscure OOB edge cases.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/scm_inq.c`
Tests `SO_INQ`/`SCM_INQ` ancillary data on AF_UNIX sockets. `send_chunks()` queues 100 fixed-size messages, `recv_chunks()` verifies each `recvmsg()` carries an `SCM_INQ` cmsg whose integer matches `ioctl(SIOCINQ)`, and only `SOCK_STREAM` is expected to support `SO_INQ` (`SOCK_DGRAM`/`SOCK_SEQPACKET` should fail with `ENOPROTOOPT`). Dependencies are `linux/sockios.h`, ancillary-data handling, and nonblocking UNIX socketpairs. ABI risk area is exact cmsg emission and per-socket-type support.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/scm_pidfd.c`
Exercises `SCM_PIDFD`, `SO_PASSPIDFD`, `SO_PEERPIDFD`, and credential passing across UNIX stream and datagram sockets, both pathname and abstract. Important helpers parse `/proc/self/fdinfo` (`get_pid_from_fdinfo_file`), decode control messages (`parse_cmsg`), and validate live vs dead-peer pidfds (`cmsg_check`, `cmsg_check_dead` with `PIDFD_GET_INFO`). Integration spans AF_UNIX ancillary delivery, pidfd kernel ABI, process lifecycle, and shared-memory coordination between parent and child. Risks: it depends on newer pidfd ioctls/options, uses fork/exit-status coupling as an oracle, and teardown force-kills the child if anything stalls.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/scm_rights.c`
Selftest for `SCM_RIGHTS` graph/cycle handling and `SO_PASSRIGHTS` disablement. Variants cover datagram vs stream, listener-backed vs socketpair-backed topologies, optional `MSG_OOB`, and explicit disabled mode via `setsockopt(... SO_PASSRIGHTS, 0)`; tests send FDs in self-referential, cyclic, and SCC-like graphs. Integration role is to catch refcount/inflight-FD accounting bugs and ensure socket counts in `/proc/net/protocols` return to zero in a fresh netns. Study notes: the socket-counting check is a leak detector; disabled-mode assertions expect `EPERM`.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/so_peek_off.c`
Tests AF_UNIX `SO_PEEK_OFF` semantics for stream, datagram, and seqpacket sockets. The fixture sets `SO_RCVTIMEO_NEW` and initializes `SO_PEEK_OFF=0`; macros then verify how repeated `MSG_PEEK` advances the internal offset across single-chunk, multi-chunk, blocking, and skb-boundary cases. Integration role is narrow but ABI-sensitive because `SO_PEEK_OFF` behavior differs by socket type, especially around partial peeks and packet boundaries. Risk/study note: the async macro uses forked senders with small sleeps, so timing assumptions are intentional but could make failures noisy.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/unix_connect.c`
Tests namespace interactions for pathname vs abstract AF_UNIX sockets. Variants combine `SOCK_STREAM`/`SOCK_DGRAM`, pathname/abstract addresses, and optional `CLONE_NEWNET`, asserting that pathname sockets remain reachable across netns changes while abstract sockets in a new netns fail with `ECONNREFUSED`. Dependencies are plain AF_UNIX bind/listen/connect and `unshare()`. This is effectively an ABI test for address scoping rules.

## `sources/bpf-next/tools/testing/selftests/net/af_unix/unix_connreset.c`
Documents and tests AF_UNIX close/EOF/`ECONNRESET` behavior for stream, seqpacket, and datagram sockets. The three tests cover normal peer close, peer close with unread data, and server close before `accept()` on connection-oriented sockets. Integration role is strong as a behavioral contract: stream/seqpacket should EOF on clean close and `ECONNRESET` on unread-data/reset paths, while datagram should stay at `EAGAIN`. Risk is low; this is a straightforward regression harness.

## `sources/bpf-next/tools/testing/selftests/net/altnames.sh`
Shell test for interface alternative names via `ip link property ... altname`. It creates a dummy device, adds short and long altnames, verifies `ip -j -p link show` JSON fields with `jq`, deletes one altname, and confirms lookup failure. Dependencies are `iproute2`, `jq`, and `forwarding/lib.sh`; integration focus is rtnetlink/iproute2 exposure of altname metadata.

## `sources/bpf-next/tools/testing/selftests/net/amt.sh`
End-to-end AMT tunnel topology test using four namespaces: listener, gateway, relay, source. The script configures veths, AMT gateway/relay devices, multicast routes via `smcrouted`, IPv4/IPv6 forwarding and TTL/HL mangling, then validates relay discovery and multicast delivery including large “torture” streams. Dependencies are extensive: `ip`, `iptables`, `ip6tables`, `smcrouted`, `smcroutectl`, `socat`, `nc`, `jq`, and `lib.sh`. Risks are environmental flakiness and high setup complexity; this is more system-integration coverage than minimal unit testing.

## `sources/bpf-next/tools/testing/selftests/net/arp_ndisc_evict_nocarrier.sh`
Tests `{arp,ndisc}_evict_nocarrier` sysctls for IPv4 and IPv6 neighbor cache eviction after link carrier loss. It sets up veth topologies, establishes ARP/ND entries, toggles per-interface or `all.*` sysctls, forces peer-down/NOCARRIER, and checks whether neighbor entries persist. Dependencies are root privileges, namespaces, sysctl, ping, and helper functions from `lib.sh`. Study note: the IPv4 and IPv6 halves use different namespace patterns; the test is sensitive to distro/network policy quirks, as the script already hints.

## `sources/bpf-next/tools/testing/selftests/net/arp_ndisc_untracked_subnets.sh`
Validates router acceptance of gratuitous ARP and untracked neighbor advertisements under varying `arp_accept` and `accept_untracked_na` settings. IPv4 uses `arping -A -U`; IPv6 uses namespace-local TC flower filters to observe unsolicited NAs and checks neighbor table state under same-subnet vs different-subnet inputs. Dependencies include `ip`, `tc`, `arping`, `tcpdump`, root privileges, and `lib.sh`. Integration role is neighbor-discovery policy verification; study note: the script mutates global shell vars like `HOST_ADDR[_V6]`, so reading flow carefully matters.

## `sources/bpf-next/tools/testing/selftests/net/bareudp.sh`
Comprehensive topology test for bareudp encapsulation over IPv4 and IPv6, carrying IPv4, IPv6, and MPLS-unicast payloads. It builds four namespaces in a line, configures underlay veth pairs, overlay addressing/routes, then programs TC `flower + tunnel_key + mirred` filters into intermediate namespaces and runs reachability checks for each payload/underlay combination, including multiproto mode. Dependencies are `iproute2` bareudp support, `tc`, MPLS sysctls, namespace helpers, and ping/ping6. Risks are setup size and reliance on exact TC/bareudp feature support; as research material this file is the clearest executable documentation of bareudp usage patterns.

## `sources/bpf-next/tools/testing/selftests/net/bench/Makefile`
Registers the benchmark kernel module subtree (`TEST_GEN_MODS_DIR := page_pool`) and one shell driver script. Integration role is simple: it makes the page_pool kernel-benchmark module buildable via selftests infrastructure.

## `sources/bpf-next/tools/testing/selftests/net/bench/page_pool/Makefile`
Out-of-tree kernel module Makefile for the page_pool benchmark. It sets `obj-m += bench_page_pool.o`, composes it from `bench_page_pool_simple.o` and `time_bench.o`, and dispatches to the kernel build tree via `make -C $(KDIR) M=$(...) modules`. Dependencies are a configured kernel build tree and module build environment; this is binary-tooling-relevant because it controls module object composition.

## `sources/bpf-next/tools/testing/selftests/net/bench/page_pool/bench_page_pool_simple.c`
Kernel benchmark module for page_pool paths. Key knobs are `run_flags` and `loops` module params, baseline microbenchmarks (`for_loop`, `atomic_inc`, `lock`), and page_pool benchmarks that compare direct recycle, ptr_ring return, and allocator-return paths through `time_bench_loop()`. Dependencies are page_pool APIs, softirq context checks, and the local `time_bench` framework. Risk/study notes: comments admit the “fast path” benchmark is in no-softirq context, so results are partial; `page_pool_destroy(pp)` after a failed `page_pool_create()` would be unsafe if `pp` is an error pointer, though the code jumps to `out:` unconditionally.

## `sources/bpf-next/tools/testing/selftests/net/bench/page_pool/time_bench.c`
Generic in-kernel timing engine used by the benchmark module. It supports TSC, wall-clock, and optionally PMU counters, computes per-call statistics in `time_bench_calc_stats()`, prints results from `time_bench_loop()`, and can coordinate concurrent per-CPU runs with kthreads and completions. Dependencies include perf events, timekeeping, CPU masks, and scheduler APIs. Risks: PMU support is explicitly labeled broken/incomplete, arithmetic paths assume large enough loop counts, and several DEBUG-style warnings suggest this is a lab tool rather than hardened benchmark infra.

## `sources/bpf-next/tools/testing/selftests/net/bench/page_pool/time_bench.h`
Header defining the benchmark ABI: `time_bench_record`, synchronization structs, TSC helpers, PMU helpers, and inline `time_bench_start/stop`. It is binary-tooling-relevant because record layout and flags (`TIME_BENCH_LOOP/TSC/WALLCLOCK/PMU`) are shared between benchmark bodies and reporting code. Study notes: TSC assembly is x86-specific and comments explicitly warn about guests/other architectures; this is reusable but not architecture-neutral.

## `sources/bpf-next/tools/testing/selftests/net/bench/test_bench_page_pool.sh`
Simple driver that unloads/reloads `bench_page_pool.ko`, grabs the last 10 `dmesg` lines, and extracts three result classes with `grep -E`. Dependencies are module load privileges and the benchmark module path. Risk is that parsing `dmesg | tail -10` is fragile if unrelated kernel logs interleave.

## `sources/bpf-next/tools/testing/selftests/net/big_tcp.sh`
Namespace-based BIG TCP test for both IPv4 and IPv6. It sets large `gro/gso_*_max_size` values on a client-router-server topology, inserts TC conntrack actions on the router ingress, uses `iptables`/`ip6tables` raw-length counters to prove packets exceed 65535 bytes, and drives traffic with `netperf`. Dependencies are `netperf`, `ethtool`, `tc`, iproute2 support for `gso_ipv4_max_size`, and root privileges. Integration role is feature validation across GRO/GSO/TSO permutations, not just a socket-level test.

## `sources/bpf-next/tools/testing/selftests/net/bind_bhash.c`
Benchmark-style C helper that fills a bind-hash bucket with `SO_REUSEPORT` listeners, then times binding the same port on another address. Important symbols are `MAX_THREADS`, `MAX_CONNECTIONS`, `bind_socket()`, the thread `setup()` loader, and CLI args `<port> <ipv6|ipv4> <bind-addr>`. Dependencies are pthreads and loopback/local addressing. Risk: cleanup has a visible bug (`for (j = 0; i < MAX_THREADS; i++)`) so the nested close loop uses the wrong index variable and will misbehave; as research material this is more a stress probe than a polished benchmark.

## `sources/bpf-next/tools/testing/selftests/net/bind_bhash.sh`
Wrapper around `bind_bhash` that creates a netns/veth environment, optionally selects IPv4/IPv6 and custom address/port, raises `ulimit -n`, and executes the helper inside the namespace. Integration role is operational: it supplies an isolated environment and enough file descriptors to populate the bind hash meaningfully. Study note: unlike the C helper, this script does not validate results beyond program exit.

## `sources/bpf-next/tools/testing/selftests/net/bind_timewait.c`
Kselftest ensuring rebinding to a port in TIME_WAIT fails with `EADDRINUSE`. `create_timewait_socket()` establishes and tears down a loopback TCP connection, then the test attempts a fresh bind on the same local address (loopback or wildcard variant). Dependencies are minimal AF_INET stream socket APIs. This is a focused kernel socket-state ABI test.

## `sources/bpf-next/tools/testing/selftests/net/bind_wildcard.c`
Large matrix test for IPv4, IPv6, and IPv4-mapped IPv6 wildcard/local binding conflicts under plain bind, `SO_REUSEADDR`, and `SO_REUSEPORT`. The core is the massive variant table encoding expected `errno` values for eight subsequent bind attempts after two seed sockets, with optional `IPV6_V6ONLY`. Integration role is as an executable specification for wildcard conflict rules across address families. Study note: the variant table is the main artifact here; if behavior changes, expected arrays are the canonical diff point.

## `sources/bpf-next/tools/testing/selftests/net/bpf.mk`
Shared BPF build rules for net selftests. It computes Clang system include forwarding for `--target=bpf`, builds `libbpf.a` into a scratch area, and compiles `*.bpf.c` into BPF objects with kernel/UAPI headers. Dependencies are Clang, libbpf source tree, and the kernel UAPI headers; binary-tooling relevance is high because include-path and target handling determine whether BPF samples compile reproducibly across architectures, including special `__riscv_xlen` defines.

## `sources/bpf-next/tools/testing/selftests/net/bpf_offload.py`
Large Python integration suite for BPF offload using `netdevsim`, `bpftool`, `ip`, `tc`, and debugfs. Important symbols are the command wrappers, `DebugfsDir`, `BpfNetdevSimDev`/`BpfNetdevSim`, helpers for listing/pinning programs/maps, extack/verifier-log checks, and the long main flow that tests TC offload, XDP offload, multi-attach, device-bound program reuse, namespace visibility, map operations, and teardown/orphan semantics. Dependencies are broad: root, bpftool, netdevsim, debugfs, tc/ip JSON output, compiled sample BPF objects, and modern kernel offload features. Risks/study notes: this is effectively a full-feature regression harness; many checks are timing-sensitive and rely on driver-specific debugfs controls and exact extack strings.

## `sources/bpf-next/tools/testing/selftests/net/bridge_stp_mode.sh`
Bridge STP mode selftest for the `IFLA_BR_STP_MODE` netlink attribute. It verifies default `auto`, user/kernel/auto transitions, rejection of mode changes while STP is active, idempotent same-mode sets, userspace-vs-kernel STP selection in namespaces, atomic `stp_mode + stp_state` updates, and persistence across disable/enable cycles. Dependencies are `iproute2` bridge support with `stp_mode`, `jq`, and namespace helpers from `lib.sh`. Integration role is precise rtnetlink/bridge policy coverage.

## `sources/bpf-next/tools/testing/selftests/net/bridge_vlan_dump.sh`
Tests bridge VLAN range grouping logic in detailed dumps. By creating adjacent VLANs and changing per-VLAN state such as `neigh_suppress`, `mcast_max_groups`, observed multicast group count, and inherited `mcast_enabled`, it asserts whether `bridge -d vlan show` should collapse entries into `10-11` or keep them separate. Dependencies are bridge VLAN global/port configuration, MDB operations, and `lib.sh`. Study note: this is effectively a dump-format correctness test tied to underlying per-VLAN option equality.

## `sources/bpf-next/tools/testing/selftests/net/broadcast_ether_dst.sh`
Verifies that IPv4 broadcast pings emit Ethernet destination `ff:ff:ff:ff:ff:ff`. It sets up a client/server veth pair, installs a static ARP entry for the gateway, captures one ICMP packet with `tcpdump`, and parses the Ethernet destination from the pcap. Dependencies are namespaces, `arp`, `tcpdump`, and `lib.sh`. Integration focus is L2 output correctness for broadcast traffic.

## `sources/bpf-next/tools/testing/selftests/net/broadcast_pmtu.sh`
Checks that a local broadcast route’s MTU is respected. The script creates a veth pair with client MTU 9000 and server MTU 1500, rewrites the client’s local broadcast route to `mtu 1500`, enables ICMP broadcast replies on the server, and sends an oversized broadcast ping with `-M want`. Dependencies are namespaces and route manipulation; the test is minimal but targets broadcast PMTU handling specifically.

## `sources/bpf-next/tools/testing/selftests/net/busy_poll_test.sh`
System-level busy-poll test using two linked `netdevsim` devices placed into separate namespaces. It configures a server/client path, then runs a `busy_poller` helper with tunables for busy-poll usecs/budget, suspend timeout, and NAPI threaded mode; file integrity is validated by comparing MD5 sums after `socat` transfer. Dependencies are `netdevsim`, sysfs device-link controls, `ethtool`, `socat`, the generated `busy_poller` binary, and root privileges. Risks are heavy environment dependence and coupling to netdevsim sysfs ABI, but it covers the end-to-end receive path that unit tests would miss.
