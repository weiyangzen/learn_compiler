## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_meta.sh`
- Purpose: selftest for nftables `meta` matches on loopback traffic inside one netns, validating `iif/iifname/iifgroup/iiftype`, `oif/*`, `nfproto`, `l4proto`, `mark`, `cpu`, and time-range matching.
- Important symbols/configuration: `ksft_skip=4`; one temporary namespace `ns0`; nft table `inet filter` with many named counters; `currentyear/lastyear` drive `meta time` rules; `check_one_counter()` and `check_lo_counters()` implement assertions.
- Dependencies: `nft`, `ip netns`, `ping`, `taskset`, loopback setup, and a kernel/userspace combo that supports named nft counters and `meta cpu/time`.
- Integration role: minimal functional coverage for metadata extraction and counter increments across input/output hooks; uses loopback ping so one request/reply yields expected `2` packets on most counters.
- Risks/study notes: packet-count assumptions are tight; `meta cpu 0` depends on `taskset -p 01 $$`; `mark 42` depends on `ping -m 42`; failure output is counter-centric, so this is a good reference for how selftests probe nft state without parsing full rulesets.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_nat.sh`
- Purpose: broad NAT regression suite covering local DNAT, port-only DNAT, masquerade, redirect, port-shadowing mitigations, stateless rewrite, and DNAT clash behavior across IPv4/IPv6 and `ip`/`ip6`/`inet` families.
- Important symbols/configuration: `test_inet_nat` gates `inet` family subtests; shared filter counters/maps in every namespace classify traffic by peer IP; helpers like `check_counters()`, `check_ns0_counters()`, `reset_counters()`, `listener_ready()`, `file_cmp()`.
- Dependencies: `lib.sh` for namespace helpers and busywait; `nft`, `ip netns`, `ping`, `socat`, optionally `conntrack`; several tests rely on NAT hooks, conntrack, fragment handling, and nft maps/sets.
- Integration role: acts as the main end-to-end nftables NAT functional suite, using namespace `ns0` as router/local origin and `ns1/ns2` as peers to validate both datapath behavior and counter visibility.
- Risks: many checks hardcode exact byte counts (`84`, `104`, `4164`), so packet format changes can break tests; some tests mutate global rulesets with `flush ruleset`; heavy use of background `socat`/timeouts can expose timing flakes.
- Study notes: `test_port_shadow*()` is useful for conntrack/NAT corner cases; `test_stateless_nat_ip()` shows pre-defrag stateless address rewrite via nft maps; `test_dnat_clash()` focuses on UDP conntrack stability when destination changes across steps.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_nat_zones.sh`
- Purpose: validates conntrack zones plus NAT source-port reallocation when many clients share identical addresses and source ports but are isolated by per-interface policy routing and per-interface conntrack zones.
- Important symbols/configuration: `maxclients` defaults to `100` and drops on slow machines; gateway namespace `gw`, server `srv`, many clients `cl1..clN`; nft `inet raw` table uses `iiftomark` and `iiftozone` maps plus dynamic sets `inicmp`, `inflows`, `inflows6`.
- Dependencies: `lib.sh`, `nft`, `conntrack`, `ip`, optionally `socat`; also raises neighbor GC sysctls to sustain many namespaces/neighbors.
- Integration role: stress-style functional test for interaction among fwmark policy routing, ct zones, NAT masquerade, and flow accounting under tuple collisions.
- Risks: scale-sensitive and timing-sensitive; lots of dynamic namespace/device creation; one line uses `echo` piped into `ip -batch`, so failures can be harder to localize; a failed ping/connect may cascade into misleading counter failures.
- Study notes: the nft program is the key artifact here: `ct original zone set meta iifname map @iiftozone`, `meta mark set ...`, and `ct mark set meta mark` on postrouting/reply path show how the gateway keeps same-address clients separate.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_queue.sh`
- Purpose: exhaustive nfqueue selftest covering all hooks, multiple base chains, bypass vs drop semantics, TCP/UDP/SCTP handling, requeueing, VRF, stress, GRO/conntrack preservation, and queue teardown races.
- Important symbols/configuration: namespaces `ns1/ns2/ns3/nsrouter`; `load_ruleset()` installs queue rules across prerouting/input/forward/output/postrouting; `load_counter_ruleset()` prevents reinjection ambiguity; numerous targeted tests (`test_tcp_forward`, `test_udp_nat_race`, `test_udp_gro_ct`, `test_queue_stress`, `test_queue_removal`).
- Dependencies: `lib.sh`, local helper binaries `./nf_queue` and `./connect_close`, `nft`, `socat`, `ss`, `ethtool`, `modprobe sctp`; some tests need SCTP support and `nfnetlink_queue` module autoloading.
- Integration role: validates both nft queue statement semantics and kernel nfqueue/conntrack behavior under reinjection, delay, segmentation, and high concurrency.
- Risks: one of the flakiest-looking scripts here due to background listeners, large temp files, race-sensitive conntrack expectations, stress loads, and kernel-taint checks; it frequently `flush ruleset`, so it assumes strong control over namespace state.
- Study notes: `nf_queue_wait()` polling `/proc/self/net/netfilter/nfnetlink_queue` is the readiness primitive; `test_udp_gro_ct()` is especially valuable for studying GRO + software segmentation + skb conntrack retention across userspace queueing.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_synproxy.sh`
- Purpose: verifies nftables `synproxy` can proxy TCP handshakes and still allow an `iperf3` transfer through a forwarding namespace that otherwise drops SYNs.
- Important symbols/configuration: namespaces `nsr/ns1/ns2`; router enables IPv4 forwarding on both veths and sets `nf_conntrack_tcp_loose=0`; nft table `inet filter` uses `notrack` on SYNs in prerouting and `synproxy mss 1460 sack-perm timestamp` in forward.
- Dependencies: `lib.sh`, `nft`, `iperf3`, `nf_conntrack` module, `ip netns`.
- Integration role: narrow functional test for the nft synproxy statement in a routed topology, ensuring the data path works rather than only rule insertion.
- Risks/study notes: IPv4-only; hardcoded MSS/options; relies on `iperf3` server startup timing (`sleep 1`); if baseline routing or conntrack state is off, the failure mode can look like generic transport failure instead of synproxy-specific breakage.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_tproxy_tcp.sh`
- Purpose: tests TCP transparent proxying for forwarded and locally originated traffic in both IPv4 and IPv6.
- Important symbols/configuration: namespaces `ns1/ns2/ns3/nsrouter`; central `test_tproxy()` synthesizes nft rules, policy routing (`fwmark 1 table 100`), a transparent echo proxy on port `12345`, and backend servers on `ns2/ns3` port `8080`.
- Dependencies: `lib.sh`, `nft`, `socat`, policy routing support, `ip netns`, `ss`.
- Integration role: verifies that only traffic to `ns2:8080` is intercepted and echoed back by the tproxy listener, while traffic to `ns3` reaches the real server; also distinguishes local-output interception from forwarded interception by adding an output hook only in `"local"` mode.
- Risks: timing-sensitive listener startup; cleanup removes fwmark rules but does not explicitly flush nft rules inside `test_tproxy()` beyond overwriting with `flush ruleset`; output expectations depend on `socat` behavior and transparent socket support.
- Study notes: the core pattern is `tproxy $ip_proto to :12345 meta mark set 1 accept` plus a local route to the original destination in table `100`; this is a compact example of nft tproxy plumbing.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_tproxy_udp.sh`
- Purpose: UDP counterpart to the TCP tproxy test, limited to forwarded traffic for IPv4 and IPv6.
- Important symbols/configuration: same 4-namespace topology as the TCP script; `test_tproxy_udp_forward()` sets `prerouting` tproxy rules to intercept only `ns2:8080`; the proxy echoes by relaying between `udp-listen:12345` and `ns1:18888` while binding transparently as `ns2:8080`.
- Dependencies: `lib.sh`, `nft`, `socat`, policy routing, `ip netns`, `ss`.
- Integration role: checks that forwarded UDP datagrams to `ns2` are intercepted and echoed, while traffic to `ns3` or router-originated traffic remains non-proxied.
- Risks: UDP tests are slower (`timeout=15`) and inherently more timing-sensitive; the proxy uses source port `18888` and `shut-none`, so behavior is tightly coupled to `socat` quirks.
- Study notes: unlike the TCP version, this file does not test local-output interception; the proxy setup is a good reference for transparent UDP rebinding semantics in user space.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_zones_many.sh`
- Purpose: measures insertion throughput for many otherwise-identical conntrack entries separated by distinct zones, both via packet path and via `conntrack -I`.
- Important symbols/configuration: `zones=2000` (reduced on slow machines); nft `inet raw` table has a `rndzone` map and an output rule `ct zone set numgen inc mod 65536 map @rndzone`; two benchmark-like functions `test_zones()` and `test_conntrack_tool()`.
- Dependencies: `lib.sh`, `nft`, `socat`, optionally `conntrack`; uses millisecond timestamps via `date +%s%3N`.
- Integration role: more of a scale/perf sanity test than a semantic correctness test, ensuring the kernel accepts many tuple-colliding entries when zones differ.
- Risks: output is performance-oriented and environment-sensitive; if `conntrack` tool is absent the second half skips; the packet-path test sends UDP to localhost with fixed source port, so failures likely indicate conntrack/zone handling rather than routing.
- Study notes: useful for understanding zone assignment with `numgen`; the distinction between packet-path insertion and ctnetlink insertion is explicit.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/packetdrill/common.sh`
- Purpose: shared packetdrill/netfilter setup script that normalizes kernel networking state before tests run.
- Important symbols/configuration: loads `nf_conntrack`, enables invalid conntrack logging, flushes `ip tcp_metrics`, sets TCP buffer sysctls, congestion control to `cubic`, disables `tcp_slow_start_after_idle` and ECN, sets `tcp_notsent_lowat`, installs `pfifo` qdisc on `tun0`, and primes conntrack via `$xtables -A INPUT -m conntrack --ctstate NEW -p tcp --syn`.
- Dependencies: shell environment must provide `$xtables`; requires `modprobe`, `sysctl`, `ip`, `tc`.
- Integration role: environment bootstrap for packetdrill-based selftests, making timing and transport behavior more deterministic.
- Risks/study notes: mutates global sysctls and qdisc in the current namespace; assumes `tun0` exists; the final `$xtables` line is a hard dependency on caller-provided command selection.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/rpath.sh`
- Purpose: validates reverse-path filtering matches in iptables, ip6tables, and nftables, including operation when the receiving interface is enslaved to a VRF.
- Important symbols/configuration: detects legacy/current iptables binaries and nft; builds two-netns topology with normal path (`v0`) and asymmetric return path (`d0`); helper checks `ipt_zero_rule()`, `ipt_zero_reverse_rule()`, `nft_zero_rule()`, and `testrun()`.
- Dependencies: `lib.sh`, at least one of `iptables`, `ip6tables`, or `nft`; `ip netns`, `vrf`, `dummy`, neighbor manipulation.
- Integration role: cross-framework consistency test for rpfilter semantics, using both direct match and inverted match counters.
- Risks: expects exact rule-counter text formats from iptables/nft list commands; uses manual permanent neighbors to avoid ND/ARP dependence; nft counters are reset by deleting and replaying the table, which is clever but brittle.
- Study notes: the nft equivalent of rpfilter is `fib saddr . iif oif exists`; the test explicitly distinguishes martian traffic from normal routed traffic.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/sctp_collision.c`
- Purpose: small SCTP reproducer for simultaneous-connect/collision behavior between a “server” and “client”.
- Important symbols/configuration: CLI requires `server|client LOCAL_IP LOCAL_PORT REMOTE_IP REMOTE_PORT`; uses one `SOCK_SEQPACKET` SCTP socket, binds, listens, sets `SO_RCVTIMEO` to 25s, then both sides call `connect()` with carefully placed `sleep/usleep`.
- Dependencies: SCTP socket support and libc networking headers.
- Integration role: helper binary for selftests that need to recreate SCTP INIT/INIT_ACK timing issues and verify message exchange survives.
- Risks: timing-driven by fixed sleeps; uses `inet_addr()`/`atoi()` without validation; server calls `listen()` then `connect()` on the same socket, which is unusual and intentional for the test scenario.
- Study notes: the comments explain the sequencing goal better than the code structure does; message payload is just `"hello"`.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/udpclash.c`
- Purpose: concurrent UDP sender that creates many same-tuple packets to exercise conntrack clash resolution under insertion races.
- Important symbols/configuration: `THREAD_COUNT 128`; one nonblocking UDP socket bound to ephemeral local address; global spin variable `wait`; `thread_main()` sends `"foo"` simultaneously; `run_test()` joins threads and counts echoed replies.
- Dependencies: pthreads and standard sockets.
- Integration role: stress helper for NAT/conntrack tests where parallel same-flow packets should not collapse incorrectly or lose replies.
- Risks: busy-spin on `wait` is CPU-heavy; `sendto()` failure in a thread calls `exit(111)` from the whole process; timeout loop is crude; success depends on an external echoing peer.
- Study notes: validates reply source address/port as well as reply count, which makes it more than a raw packet-flood tool.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/vxlan_mtu_frag.sh`
- Purpose: regression test for br_netfilter handling of oversized VXLAN traffic with VLAN-aware bridge/VNI mappings; success criterion is “no panic”.
- Important symbols/configuration: namespaces `host/vtep/router`; single VXLAN device `vxd` in `external vnifilter` mode; bridge `br0` with VLAN filtering; tests both untagged and VLAN-tagged pings after setting `vxd mtu 1000` and sending `-s2000`.
- Dependencies: `lib.sh`, `br_netfilter` module, `ip`, `bridge`, VXLAN support.
- Integration role: crash/regression coverage rather than dataplane correctness; it builds a minimal bridge/VXLAN/VLAN topology and emits oversized traffic that should be dropped safely.
- Risks: intentionally ignores ping failure and always returns success from inner test helpers; not a correctness oracle; only useful for catching kernel crashes/warnings.
- Study notes: good reference for compact VLAN-to-VNI bridge setup using `bridge vlan ... tunnel_info` and `bridge vni add`.

## `sources/bpf-next/tools/testing/selftests/net/netfilter/xt_string.sh`
- Purpose: tests iptables `xt_string` match window semantics (`--from`, `--to`) and fragment-spanning behavior for `bm` vs `kmp`.
- Important symbols/configuration: namespace-local dummy device `d0`; pattern `"foo bar baz"` with `patlen=11`; helper functions `add_rule`, `showrules`, `zerorules`, `countrule`, `send`; installs four OUTPUT rules with different algorithms/windows.
- Dependencies: `lib.sh`, `iptables`, `socat`, `ip netns`.
- Integration role: focused behavioral regression test for string matching offsets in fragmented UDP output.
- Risks: parses `iptables -v -S` counters textually; packet construction depends on manually padding payload relative to `hdrlen=$((20+8))`; failures decrement `rc` below zero rather than setting a fixed positive error.
- Study notes: the `1495` case is the interesting one: only KMP with a sufficient `--to` should match across fragments.

## `sources/bpf-next/tools/testing/selftests/net/netlink-dumps.c`
- Purpose: kselftest harness for netlink dump edge cases: extended ACK extraction, buffer exhaustion during dumps, and socket close during in-progress generic-netlink dumps.
- Important symbols/configuration: `struct ext_ack`; parser `nl_get_extack()`; handcrafted request blobs `dump_neigh_bad` and `dump_policies`; tests `dump_extack`, `test_sanity`, `close_in_progress`, `close_with_ref`.
- Dependencies: `kselftest_harness.h`, `ynl.h`, raw netlink sockets, Linux netlink/genetlink headers, mqueue syscalls.
- Integration role: low-level ABI validation for control-plane behavior, especially strict checking and extack delivery under dump pressure.
- Risks: uses packed static request structs, so layout assumptions matter; `close_with_ref` intentionally mixes mqueue notification and a netlink fd in `sigevent`, which is subtle and kernel-behavior-specific.
- Study notes: `dump_extack` intentionally sends enough bad dump requests to trigger `ENOBUFS`/`EBUSY` before asserting eventual `EINVAL` extacks with a precise bad-attribute offset.

## `sources/bpf-next/tools/testing/selftests/net/netns-name.sh`
- Purpose: validates device moves across namespaces with respect to name conflicts, rename-on-move, alternative names, and same-ifindex creation in different netns.
- Important symbols/configuration: constants `DEV`, `DEV2`, `ALT_NAME`, `NSIM_ADDR`; uses `create_netdevsim()` for notifier-sensitive move coverage; `fail()` records errors without immediate exit.
- Dependencies: `lib.sh` helpers `setup_ns`, `cleanup_netdevsim`, `create_netdevsim`; `ip link` support for `altname` and explicit `index`.
- Integration role: targeted namespace/device-naming regression suite, especially around kernel notifier paths when moving devices.
- Risks: assumes netdevsim availability; mixes immediate-fail and accumulated-fail styles; cleanup relies on variables provided by `setup_ns`.
- Study notes: the alt-name tests are the most kernel-API-specific part: duplicate alt-names across namespaces are allowed until a move would create a collision.

## `sources/bpf-next/tools/testing/selftests/net/netns-sysctl.sh`
- Purpose: checks that network buffer sysctls (`rmem_default`, `rmem_max`, `wmem_default`, `wmem_max`) are visible in a netns but read-only there.
- Important symbols/configuration: shell is `bash -e`; loop over `{r,w}mem_{default,max}`; writes host sysctl to `300000`, reads it from a child netns, and verifies `/proc/sys/net/core/$sc` is not writable inside the netns.
- Dependencies: `lib.sh`, `sysctl`, `ip netns`.
- Integration role: namespace sysctl ABI test, ensuring these core buffer knobs are inherited/readable but not namespace-writable.
- Risks/study notes: mutates init-net sysctls and does not restore them; narrow scope but strong assertion about write permissions in procfs.

## `sources/bpf-next/tools/testing/selftests/net/nettest.c`
- Purpose: large generic networking test utility used by many selftests to exercise client/server communication, namespace switching, binding rules, device pinning, multicast, TCP MD5, pktinfo/cmsg paths, XFRM UDP encapsulation, and address expectation checks.
- Important symbols/configuration: central `struct sock_args`; modes for server/client/both via fork+IPC; helpers for namespace switching, device resolution, address parsing, socket option setup, send/recv loops, expected-address/device validation; CLI parser is extensive.
- Dependencies: broad libc/Linux networking surface: TCP/UDP/raw sockets, netns `setns`, XFRM, MD5SIG/TCP_MD5SIG_EXT, pktinfo, multicast, VRF-like device binding, getopt-long.
- Integration role: reusable binary substrate for many higher-level networking selftests; it is more a test framework component than a single test.
- Risks: very feature-dense, so subtle interactions are possible; some error handling mixes return-code conventions; `try_broadcast` is global state; both-mode forks and cross-namespace behavior can complicate debugging.
- Study notes: good entry points are `struct sock_args`, `do_server()`, `do_client()`, `connectsock()`, and `msg_loop()`; MD5 support includes prefix and optional ifindex binding, which is unusual and important.

## `sources/bpf-next/tools/testing/selftests/net/nk_qlease.py`
- Purpose: Python selftest suite for netkit queue leasing semantics across namespaces, devices, queue types, resize operations, deletion/move events, and multiple-lessor/multiple-lessee scenarios.
- Important symbols/configuration: helpers `wait_until()`, `create_netkit()`, `create_netkit_single()`; tests rely on `NetdevFamily.queue_create/queue_get/bind_rx`, `EthtoolFamily.channels_set`, `NetdevSimDev`, and `NetNS/NetNSEnter`; most assertions expect concrete `errno` values.
- Dependencies: `lib.py` test framework, rtnetlink/netdev/ethtool YNL bindings, `ip` command, netdevsim, netkit support.
- Integration role: authoritative behavioral spec for queue-leasing ABI from userspace, including persistence across link flaps and netns moves, cleanup on device/netns destruction, and capacity constraints.
- Risks: very stateful and environment-dependent; many tests create/delete netns and devices asynchronously, so `wait_until()` guards matter; correctness depends on kernel implementation details like NAPI creation on `ndo_open`.
- Study notes: the suite documents the model well: physical queues expose `lease` metadata, virtual queues generally do not; `netns-id` presence differentiates cross-namespace leases; resize failures around leased queues are explicitly covered.

## `sources/bpf-next/tools/testing/selftests/net/nl_netdev.py`
- Purpose: tests the `netdev` generic netlink family, mainly device dump semantics, NAPI enumeration/threading control, queue reset behavior, and page-pool visibility/lifetime.
- Important symbols/configuration: uses one `NetdevFamily` instance; helper tests `empty_check`, `lo_check`, `dev_dump_reject_attr`, `napi_list_check`, `napi_set_threaded`, `dev_set_threaded`, `nsim_rxq_reset_down`, `page_pool_check`.
- Dependencies: `lib.py`, YNL-generated `NetdevFamily`, `NetdevSimDev`, sysfs `/sys/class/net/.../threaded`, `ip`.
- Integration role: control-plane ABI validation for netdev genetlink and related sysfs interactions, with netdevsim providing deterministic queue/NAPI/page-pool behavior.
- Risks: some checks rely on sysfs writes via `os.system()` rather than structured APIs; page-pool cleanup is time-based and uses busy wait; assumptions about loopback xdp feature arrays being empty are kernel-version-sensitive.
- Study notes: `dev_dump_reject_attr()` is a precise policy test using extack contents; `page_pool_check()` is useful for attached vs detached page-pool lifecycle semantics.

## `sources/bpf-next/tools/testing/selftests/net/nl_nlctrl.py`
- Purpose: tests the `nlctrl` generic netlink control family, especially family info and policy dump resolution for `netdev` and `ethtool`.
- Important symbols/configuration: `getfamily_do()` inspects op flags; `getfamily_dump()` validates family presence; `getpolicy_dump()` compares split-op policies (`netdev`) with full-op policies (`ethtool`); `getpolicy_by_op()` checks attribute-name resolution.
- Dependencies: `lib.py`, `NlctrlFamily`, plus `NetdevFamily` and `EthtoolFamily` for policy queries.
- Integration role: validates metadata/ABI discoverability used by YNL clients and tests generated policy maps rather than data-plane behavior.
- Risks/study notes: the comments note odd `ops` formatting from nlctrl; command IDs are hardcoded for some assertions, so op renumbering would break tests even if semantics stayed stable.

## `sources/bpf-next/tools/testing/selftests/net/openvswitch/Makefile`
- Purpose: kselftest make fragment for the Open vSwitch selftest directory.
- Important symbols/configuration: `top_srcdir`; `CFLAGS += -Wall -Wl,--no-as-needed -O2 -g -I$(top_srcdir)/usr/include $(KHDR_INCLUDES)`; `TEST_PROGS := openvswitch.sh`; `TEST_FILES := ovs-dpctl.py`; `EXTRA_CLEAN := test_netlink_checks`; includes `../../lib.mk`.
- Dependencies: kselftest build system via `lib.mk`; kernel headers via `KHDR_INCLUDES`; any referenced scripts/binaries.
- Integration role: declares which artifacts are executable tests vs ancillary files and inherits the common selftest build/install rules.
- Risks/study notes: no custom build targets here, so behavior is almost entirely delegated to `lib.mk`; `-Wl,--no-as-needed` is notable because it affects link semantics if compiled helpers are added later.
