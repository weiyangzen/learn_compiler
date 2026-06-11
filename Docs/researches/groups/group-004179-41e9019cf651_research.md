## `sources/bpf-next/samples/bpf/task_fd_query_user.c`
- Purpose: userspace regression test for `bpf_task_fd_query()`, covering kprobe/kretprobe/uprobe/uretprobe descriptors created through both tracingfs/debugfs-style events and perf PMU probe events.
- Key pieces: `progs[]`/`links[]` hold the loaded sample BPF programs from `argv[0]_kern.o`; `bpf_find_probe_type()` and `bpf_get_retprobe_bit()` read PMU metadata from sysfs; `test_debug_fs_kprobe()`, `test_nondebug_fs_probe()`, and `test_debug_fs_uprobe()` validate returned `buf`, `fd_type`, `probe_offset`, and `probe_addr`.
- Integration/risk/study notes: depends on libbpf, perf-event syscalls, kallsyms helpers, tracingfs, and kernel probe PMUs; it assumes the paired kernel object exposes two attachable probe programs and hard-codes symbol names plus an x86-64-only offset case; uprobe offset calculation is intentionally non-portable and the comment admits proper ELF parsing is the real solution.

## `sources/bpf-next/samples/bpf/tc_l2_redirect.sh`
- Purpose: end-to-end shell test harness for TC L2-to-tunnel redirection samples, building namespaces, veth pairs, tunnels, routes, sysctls, and validating ping reachability.
- Key pieces: `config_common()` creates the two-netns topology and loads ingress TC programs; `l2_to_ipip()` and `l2_to_ip6tnl()` vary tunnel type and ingress vs egress redirect path; `cleanup()` restores `rp_filter`, IPv6 forwarding, IPv6 enablement, namespaces, links, and the pinned `tun_iface` map.
- Integration/risk/study notes: depends on `tc_l2_redirect_kern.o`, `tc_l2_redirect` userspace map updater, `ip`, `tc`, and root privileges; it writes global sysctls and assumes `/sys/fs/bpf/tc/globals/tun_iface` pinning behavior from tc’s loader; failures before cleanup can leave host networking state dirty.

## `sources/bpf-next/samples/bpf/tc_l2_redirect_kern.c`
- Purpose: TC clsact programs that detect selected VIP traffic and redirect it into IPIP or IPv6 tunnel devices, plus a guard program that drops non-tunnel VIP traffic on the remote side.
- Key pieces: legacy pinned-array map `tun_iface` stores one output ifindex; `is_vip_addr()` matches `10.10.1.0/24` for IPv4 and only the first 32 bits of `2401:face::/32` for IPv6; sections `l2_to_iptun_ingress_forward`, `l2_to_iptun_ingress_redirect`, `l2_to_ip6tun_ingress_redirect`, and `drop_non_tun_vip` implement forwarding, encapsulation metadata setup via `bpf_skb_set_tunnel_key()`, and enforcement.
- Integration/risk/study notes: loaded by `tc` and coordinated by the shell script plus `tc_l2_redirect_user.c`; uses old `bpf_elf_map`/global pinning style instead of modern CO-RE/libbpf map declarations; tunnel endpoints and TTL are hard-coded, helper return values are ignored, and IPv6 VIP matching is prefix-only rather than full-address aware.

## `sources/bpf-next/samples/bpf/tc_l2_redirect_user.c`
- Purpose: tiny userspace utility that updates the pinned `tun_iface` array map with the selected tunnel interface index.
- Key pieces: parses `-U <pinned-map>` and `-i <ifindex>`, opens the pinned object with `bpf_obj_get()`, then writes key `0` via `bpf_map_update_elem()`.
- Integration/risk/study notes: intended to be called from `tc_l2_redirect.sh` after the pinned map exists; there is no validation of map type/value size beyond kernel-side rejection; the `getopt` string includes unused `F:` and help text mentions `-h`, but no explicit `-h` case exists.

## `sources/bpf-next/samples/bpf/tcbpf1_kern.c`
- Purpose: classic TC sample showing header mutation helpers and redirect/clone-redirect actions.
- Key pieces: helper wrappers `set_ip_tos()`, `set_tcp_ip_src()`, and `set_tcp_dest_port()` update packet bytes and checksums using `bpf_l3_csum_replace()` / `bpf_l4_csum_replace()`; section `classifier` rewrites TCP packets; other sections demonstrate `bpf_redirect()` and `bpf_clone_redirect()` for xmit/recv semantics.
- Integration/risk/study notes: depends on `bpf_legacy.h` load helpers (`load_byte`, `load_word`, `load_half`) and old TC section naming; no explicit bounds checks are done before field reads, relying on skb access model and verifier support; `skb->ifindex + 1` is purely demonstrative and assumes a predictable neighboring device.

## `sources/bpf-next/samples/bpf/tcp_basertt_kern.c`
- Purpose: cgroup `sockops` sample that overrides TCP base RTT to `80` microseconds for IPv6 peers deemed to be in the same datacenter and using congestion control `"nv"`.
- Key pieces: only handles `BPF_SOCK_OPS_BASE_RTT`; compares the first 5.5 bytes of local/remote IPv6 addresses; fetches `TCP_CONGESTION` with `bpf_getsockopt()` and sets `skops->reply`.
- Integration/risk/study notes: intended for `bpftool cgroup attach ... sock_ops`; DEBUG `bpf_printk()` adds noise and overhead; policy is hard-coded and simplistic, and unsupported ops return `-1` via `reply` while the program still returns `1` to indicate handled hook execution.

## `sources/bpf-next/samples/bpf/tcp_bufs_kern.c`
- Purpose: cgroup `sockops` sample that increases initial receive window and send/receive buffer sizes.
- Key pieces: gates execution to test traffic using port `55601`; returns `40` for `BPF_SOCK_OPS_RWND_INIT`; on connect and passive established callbacks, uses `bpf_setsockopt()` to set `SO_SNDBUF` and `SO_RCVBUF` to `1500000`.
- Integration/risk/study notes: depends on sockops attachment and kernel support for those socket options from BPF; the test-port filter is inverted from real policy logic and would suppress most traffic; repeated `bpf_printk()` plus additive error aggregation (`rv += ...`) make failures coarse-grained.

## `sources/bpf-next/samples/bpf/tcp_clamp_kern.c`
- Purpose: cgroup `sockops` policy sample that clamps cwnd, adjusts buffers, and shortens SYN/SYN-ACK RTO for “same datacenter” IPv6 peers.
- Key pieces: returns `10` for `BPF_SOCK_OPS_TIMEOUT_INIT`; uses `bpf_setsockopt()` for `SO_SNDBUF`, `SO_RCVBUF`, and `TCP_BPF_SNDCWND_CLAMP=100`; datacenter detection is prefix equality over the first 5.5 IPv6 bytes.
- Integration/risk/study notes: same attachment model as the other TCP sockops samples; unlike most peers here, the rejected-test-port path returns `0` instead of `1`, which changes hook semantics and is worth checking; comments contain minor typos but the main risk is policy oversimplification and hard-coded values.

## `sources/bpf-next/samples/bpf/tcp_cong_kern.c`
- Purpose: cgroup `sockops` sample that switches eligible IPv6 flows to `dctcp` and requests ECN.
- Key pieces: for same-datacenter IPv6 peers, handles `BPF_SOCK_OPS_NEEDS_ECN` by replying `1`, and on active/passive established callbacks calls `bpf_setsockopt(... TCP_CONGESTION, "dctcp")`.
- Integration/risk/study notes: depends on kernel congestion-control availability and cgroup sockops support; test gating again hinges on port `55601`; unsupported ops and out-of-policy flows reply `-1`, so users studying behavior should distinguish “hook ran” from “policy accepted”.

## `sources/bpf-next/samples/bpf/tcp_dumpstats_kern.c`
- Purpose: periodically dumps selected `struct bpf_tcp_sock` counters for active TCP flows via the `sockops` RTT callback.
- Key pieces: `bpf_next_dump` is `BPF_MAP_TYPE_SK_STORAGE` keyed by socket to throttle output once per second (`INTERVAL`); on `TCP_CONNECT_CB` the program enables `BPF_SOCK_OPS_RTT_CB_FLAG`; on `RTT_CB` it fetches `bpf_tcp_sock(sk)` and prints `dsack_dups`, `delivered`, `delivered_ce`, and `icsk_retransmits`.
- Integration/risk/study notes: depends on sock storage support and `bpf_tcp_sock()` availability; it is observational rather than mutating; continuous `bpf_printk()` output can be expensive, and storage is never explicitly reclaimed in userspace because it follows socket lifetime.

## `sources/bpf-next/samples/bpf/tcp_iw_kern.c`
- Purpose: cgroup `sockops` sample that increases initial congestion window, initial receive window, and buffer sizes.
- Key pieces: test traffic is again filtered by port `55601`; returns `40` for `RWND_INIT`; on `ACTIVE_ESTABLISHED_CB` sets `TCP_BPF_IW=40`; on connect/passive-established it sets 1.5 MB send/receive buffers.
- Integration/risk/study notes: same deployment shape as the other sockops examples; passive-established does not set `TCP_BPF_IW`, only active-established does; operationally it is a narrow demonstration of helper usage, not a robust congestion policy.

## `sources/bpf-next/samples/bpf/tcp_rwnd_kern.c`
- Purpose: cgroup `sockops` sample that enlarges initial receive window for IPv6 peers that are not in the same datacenter.
- Key pieces: only meaningful on `BPF_SOCK_OPS_RWND_INIT`; compares the first 5.5 bytes of local/remote IPv6 addresses and sets `skops->reply = 40` when they differ.
- Integration/risk/study notes: highly focused single-op sample, with the familiar port `55601` test gate and DEBUG logging; because `rv` defaults to `-1`, non-matching cases explicitly signal “no override”; comments say “advertized” and use a simplified topology heuristic.

## `sources/bpf-next/samples/bpf/tcp_synrto_kern.c`
- Purpose: cgroup `sockops` sample that shortens SYN/SYN-ACK retransmission timeout to `10` ms for same-datacenter IPv6 peers.
- Key pieces: only handles `BPF_SOCK_OPS_TIMEOUT_INIT`; IPv6 prefix comparison matches the first 5.5 bytes; reply is `10` on match, `-1` otherwise.
- Integration/risk/study notes: another minimal sockops policy example with DEBUG trace output and port `55601` test gating; policy quality depends entirely on the address-prefix heuristic; useful mainly as a template for timeout override semantics.

## `sources/bpf-next/samples/bpf/tcp_tos_reflect_kern.c`
- Purpose: cgroup `sockops` sample that saves the SYN header on listen sockets and reflects the received TOS / IPv6 traffic class onto the accepted child socket.
- Key pieces: on `BPF_SOCK_OPS_TCP_LISTEN_CB` it sets `TCP_SAVE_SYN`; on `PASSIVE_ESTABLISHED_CB` it fetches `TCP_SAVED_SYN` into a local buffer sized as IPv4 or IPv6 header, extracts `iph->tos` or the IPv6 priority/flow-label-derived class, and writes it back with `IP_TOS` or `IPV6_TCLASS`.
- Integration/risk/study notes: this is a passive-side policy only; function name `bpf_basertt` is misleading and unrelated to the file’s behavior; the header buffer is sized to `sizeof(struct ipv6hdr)` and reused for IPv4, which is safe here but worth noting when adapting the pattern.

## `sources/bpf-next/samples/bpf/test_cls_bpf.sh`
- Purpose: smoke-test script for TC classifier samples `parse_simple.o`, `parse_varlen.o`, and `parse_ldabs.o`.
- Key pieces: creates a temporary veth pair, attaches each object/section to ingress `clsact`, drives packets with `pktgen_bench_xmit_mode_netif_receive.sh`, then reads drop counters from `tc -s qdisc show`.
- Integration/risk/study notes: depends on sibling pktgen tooling and root privileges; it treats any nonzero drop count as success without deeper validation; cleanup is minimal and assumes a clean environment.

## `sources/bpf-next/samples/bpf/test_lru_dist.c`
- Purpose: userspace stress/analysis tool comparing kernel LRU hash-map behavior against a “perfect LRU” model and measuring loss/miss characteristics under single- and multi-process access patterns.
- Key pieces: `pfect_lru` is a software LRU backed by a normal BPF hash map storing node pointers; `read_keys()` loads an access distribution from a file; `test_lru_loss0/1()`, `test_parallel_lru_loss()`, and `test_parallel_lru_dist()` exercise `BPF_MAP_TYPE_LRU_HASH` with and without `BPF_F_NO_COMMON_LRU`.
- Integration/risk/study notes: depends on libbpf map-creation APIs and heavy use of `assert()`, `fork()`, and CPU affinity; results are workload- and CPU-count-sensitive; it uses a normal userspace hash map to track node pointers, so this is a comparative benchmark harness rather than a correctness proof of kernel internals.

## `sources/bpf-next/samples/bpf/test_lwt_bpf.c`
- Purpose: BPF program set for testing lightweight tunnel (LWT) input/output/xmit hooks, including context access, packet reads/writes, redirection, and deliberate packet corruption/drop cases.
- Key pieces: sections like `nop`, `test_ctx`, `test_cb`, `test_data`, `test_rewrite`, `push_ll_and_redirect`, `fill_garbage`, and `drop_all`; `rewrite()` updates IP/L4 checksums for destination or source address rewrites; `__do_push_ll_and_redirect()` prepends an Ethernet header after `bpf_skb_change_head()`.
- Integration/risk/study notes: compiled with constants from the shell harness (`SRC_MAC`, `DST_MAC`, `DST_IFINDEX`) and attached by `ip route ... encap bpf`; uses `bpf_trace_printk()` extensively for verification; checksum logic is protocol-aware but still demo-grade, and missing/invalid L2 headers are intentionally exercised as failure cases.

## `sources/bpf-next/samples/bpf/test_lwt_bpf.sh`
- Purpose: full LWT test harness that compiles `test_lwt_bpf.c`, installs route-encap BPF programs, generates traffic across namespaces/veths, and validates trace output exactly.
- Key pieces: `setup_one_veth()` builds isolated test topologies; `install_test()` adds `encap bpf` routes for `xmit`, `out`, or `in` sections; many `test_*` functions issue `ping` or `netperf` and compare filtered trace output with hard-coded expectations.
- Integration/risk/study notes: depends on `clang`, `netserver`, `netperf`, tracingfs, and root privileges; it compiles the BPF object on the fly with macro-substituted MACs/ifindex; exact trace matching makes it sensitive to kernel formatting or hook-behavior changes, but that strictness is the point of the sample.

## `sources/bpf-next/samples/bpf/test_map_in_map.bpf.c`
- Purpose: ksyscall tracing sample that validates map-in-map usage for array-of-maps and hash-of-maps, including direct register-based lookups and inline typed inner-map access.
- Key pieces: inner maps `port_a` and `port_h`; result maps `reg_result_h` and `inline_result_h`; outer maps `a_of_port_a`, `h_of_port_a`, and `h_of_port_h`; `trace_sys_connect` decodes a special IPv6 destination pattern (`dead:beef::...`) to choose the test case and then performs outer lookup followed by inner lookup.
- Integration/risk/study notes: depends on CO-RE/libbpf style map definitions and a user driver that populates the maps then triggers `connect()`; the inline helpers deliberately check `inner_map == &port_a` / `&port_h`, so they are testing typed inline access rules rather than only functional lookup; only three test-case IDs are accepted.

## `sources/bpf-next/samples/bpf/test_map_in_map_user.c`
- Purpose: userspace driver for the map-in-map sample, populating inner and outer maps, attaching the tracing program, triggering the synthetic connect path, and validating both result maps.
- Key pieces: `populate_map()` inserts a random `port_key` into `PORT_A`, `PORT_H`, and each outer map, then `check_map_id()` verifies inner-map IDs are what outer lookups expose; `test_map_in_map()` crafts an IPv6 sockaddr carrying the test selector in `s6_addr16[7]`.
- Integration/risk/study notes: expects `argv[0].bpf.o` and a program named `trace_sys_connect`; intentionally uses `connect(-1, ...)` so the syscall fails with `EBADF` after the BPF program has already run; success criteria are purely the contents of `reg_result_h` and `inline_result_h`.

## `sources/bpf-next/samples/bpf/trace_event_kern.c`
- Purpose: perf-event BPF sample that captures kernel/user stack IDs keyed by command name, records sample counts, and emits helper-debug information about perf timing and sampled addresses.
- Key pieces: `counts` hash map aggregates by `struct key_t { comm, kernstack, userstack }`; `stackmap` is a stack-trace map sized to `PERF_MAX_STACK_DEPTH`; `bpf_prog1()` ignores warmup samples, gets stack IDs, optionally reads `struct bpf_perf_event_value`, prints timing/address info, and increments `counts`.
- Integration/risk/study notes: driven by the paired userspace perf-event harness; helper `bpf_perf_prog_read_value()` is expected to fail for inherited task events, which the user-side test comments on; stack ID failures and map collision behavior are part of what the sample surfaces.

## `sources/bpf-next/samples/bpf/trace_event_user.c`
- Purpose: userspace harness that loads the perf-event tracing sample, attaches it to multiple perf event configurations, generates load, drains trace_pipe in a child, and prints/deletes captured stack aggregates.
- Key pieces: `test_perf_event_all_cpu()` and `test_perf_event_task()` exercise system-wide vs task-bound perf events; `print_stacks()` walks `counts`, looks up stack IDs in `stackmap`, and clears both maps after each run; `generate_load()` uses `dd` to create CPU activity.
- Integration/risk/study notes: depends on `perf-sys.h`, kallsyms helpers, and the kernel object `argv[0]_kern.o`; `print_ksym()` appears to invert the `strstr()` checks, so `sys_read_seen` / `sys_write_seen` tracking is likely wrong and can produce misleading BUG messages; the program also kills the trace-pipe child via `err_exit()` on cleanup.

## `sources/bpf-next/samples/bpf/trace_output.bpf.c`
- Purpose: minimal perf-event-output example that emits a tiny struct on each `ksyscall/write` hit.
- Key pieces: `my_map` is a `BPF_MAP_TYPE_PERF_EVENT_ARRAY`; `bpf_prog1()` fills `{ pid, cookie=0x12345678 }` and sends it with `bpf_perf_event_output()`.
- Integration/risk/study notes: paired with `trace_output_user.c`; hard-coded `max_entries = 2` assumes a small CPU count or that libbpf/userspace config is tolerant for the demo; no filtering means every traced write syscall generates output.

## `sources/bpf-next/samples/bpf/trace_output_user.c`
- Purpose: benchmark-like userspace consumer for the perf-event-output sample, counting events until `MAX_CNT` and reporting receive rate.
- Key pieces: attaches `bpf_prog1`, opens a `perf_buffer`, validates the emitted cookie in `print_bpf_output()`, and starts a `dd if=/dev/zero of=/dev/null` producer pinned with `taskset 1`.
- Integration/risk/study notes: depends on `argv[0].bpf.o`; `kill(0, SIGINT)` sends `SIGINT` to the entire process group, so this sample is disruptive outside a contained test shell; `popen()` result is intentionally ignored and never `pclose()`d because the test ends by group signal.

## `sources/bpf-next/samples/bpf/tracex1.bpf.c`
- Purpose: CO-RE kprobe sample that logs loopback receive packets by hooking `__netif_receive_skb_core*`.
- Key pieces: section `kprobe.multi/__netif_receive_skb_core*` uses `bpf_core_read()` and `BPF_CORE_READ_STR_INTO()` to fetch `skb->dev->name` and `skb->len`; it prints only when the device name starts with `"lo"`.
- Integration/risk/study notes: paired with `tracex1_user.c`; wildcard multi-kprobe section is used to tolerate symbol variants from optimization/inlining; still depends on an unstable kprobe ABI, which the file comments call out explicitly.

## `sources/bpf-next/samples/bpf/tracex1_user.c`
- Purpose: trivial launcher for the loopback kprobe sample that attaches the BPF program, triggers loopback traffic, and tails trace output.
- Key pieces: loads `argv[0].bpf.o`, finds `bpf_prog1`, attaches it, runs `taskset 1 ping -c5 localhost`, then calls `read_trace_pipe()`.
- Integration/risk/study notes: depends on the paired BPF object and `trace_helpers.h`; no explicit termination condition exists after starting trace-pipe reading, so practical use is interactive; this is a minimal demonstration rather than a checked test harness.

## `sources/bpf-next/samples/bpf/tracex3.bpf.c`
- Purpose: block I/O latency heatmap sample using tracepoints for request start and completion.
- Key pieces: `bpf_prog1()` on `tracepoint/block/block_io_start` stores start time in `my_map`; `bpf_prog2()` on `block_io_done` computes latency, converts it to a log-scaled bucket index with `log2l()`, and increments the corresponding slot in per-CPU array `lat_map`.
- Integration/risk/study notes: paired with `tracex3_user.c`; the declared map key type for `my_map` is `long` but the code uses `struct start_key`, which is a notable mismatch and worth verifying against actual generated BTF/map metadata expectations; histogram bucketing is approximate by design.

## `sources/bpf-next/samples/bpf/tracex3_user.c`
- Purpose: interactive heatmap printer for the block-latency sample.
- Key pieces: clears `lat_map`, periodically sums per-CPU counters across `SLOTS`, prints either ANSI-color blocks or text symbols, and supports `-a` for full range plus `-t` for text-only mode.
- Integration/risk/study notes: expects `argv[0].bpf.o` and attaches every program in the object; it loops forever with `sleep(2)` and no signal handling; the user-side logic only consumes `lat_map`, leaving start-time map maintenance entirely to the kernel program.

## `sources/bpf-next/samples/bpf/tracex4.bpf.c`
- Purpose: memory-allocation lifetime tracker using allocation/free kprobes.
- Key pieces: `my_map` records `ptr -> { alloc_time_ns, caller_ip }`; `kretprobe/kmem_cache_alloc_node_noprof` inserts records using `PT_REGS_RC(ctx)` plus `BPF_KRETPROBE_READ_RET_IP`; `kprobe/kmem_cache_free` deletes records by freed pointer.
- Integration/risk/study notes: paired with `tracex4_user.c`; depends on specific allocator symbol names and unstable kprobe ABIs; it tracks raw kernel pointers in a large hash map, so it is diagnostic/demo code rather than something suited for production exposure.

## `sources/bpf-next/samples/bpf/tracex4_user.c`
- Purpose: userspace monitor that periodically dumps objects which have remained allocated for over one second.
- Key pieces: attaches both programs from `argv[0].bpf.o`, then `print_old_objects()` iterates `my_map`, compares each timestamp to `CLOCK_MONOTONIC`, clears the screen, and prints age plus recorded alloc IP.
- Integration/risk/study notes: infinite loop with one-second cadence and no signal handling; it trusts map key/value layout from the BPF side exactly; useful as a sample for reading long-lived allocation state, but not symbolized beyond raw IPs.

## `sources/bpf-next/samples/bpf/tracex5.bpf.c`
- Purpose: seccomp-path tracing sample showing BPF tail calls keyed by syscall number.
- Key pieces: `progs` is a `BPF_MAP_TYPE_PROG_ARRAY`; `bpf_prog1()` hooks `__seccomp_filter`, extracts syscall number, and tail-calls into per-syscall programs; handlers for `write`, `read`, and optionally `mmap`/`mmap2` inspect `struct seccomp_data` and print selected calls.
- Integration/risk/study notes: paired with `tracex5_user.c`, which populates `progs` and installs a trivial seccomp filter to force the kernel path; depends on `syscall_nrs.h`-generated section names like `kprobe/<nr>`; kprobe target and seccomp internals are not stable ABI.

## `sources/bpf-next/samples/bpf/tracex5_user.c`
- Purpose: loader/driver for the seccomp tail-call sample.
- Key pieces: attaches the dispatcher program, finds the `progs` map, walks all programs in the object, parses section names `kprobe/%d`, and stores program FDs into the prog array keyed by syscall number; then `install_accept_all_seccomp()` enables the kernel seccomp path and a `dd` command generates syscalls.
- Integration/risk/study notes: depends on the BPF object naming and section-name convention from the kernel file; it never checks `bpf_map_update_elem()` errors while filling the prog array; `read_trace_pipe()` makes this effectively an interactive sample.

## `sources/bpf-next/samples/bpf/tracex6.bpf.c`
- Purpose: demonstrates reading perf events from BPF via both `bpf_perf_event_read()` and `bpf_perf_event_read_value()` while triggered by kprobes.
- Key pieces: `counters` is a perf-event-array map populated by userspace; `bpf_prog1()` hooks `htab_map_get_next_key`, reads a CPU-local counter, and stores it in `values`; `bpf_prog2()` hooks `bpf_map_copy_value`, filters to hash maps by `map->map_type`, reads extended perf values, and stores them in `values2`.
- Integration/risk/study notes: driven by `tracex6_user.c`; the second hook exists because plain map lookups are often instrumentation-disabled for deadlock reasons; this sample is tightly bound to internal helper paths and kernel symbol names.

## `sources/bpf-next/samples/bpf/tracex6_user.c`
- Purpose: multi-process test harness for the perf-event-read sample across all CPUs and several perf event types.
- Key pieces: `check_on_cpu()` pins the child to one CPU, installs that CPU’s perf FD into `counters`, triggers the first kprobe via `bpf_map_get_next_key()`, then validates `values` and `values2`; `test_bpf_perf_event()` repeats this for cycles, clock, raw retired instructions, cache loads/misses, and an MSR event.
- Integration/risk/study notes: depends on perf syscall access and internal kprobe targets from the kernel sample; it forks once per configured CPU and uses `assert()` heavily, so failures abort abruptly; comments note some event types may fail under qemu.

## `sources/bpf-next/samples/bpf/xdp2skb_meta.sh`
- Purpose: convenience script for loading or unloading a cooperating XDP+TC sample that passes metadata from XDP to skb context.
- Key pieces: option parsing supports `--dev`, `--flush`, `--list`, `--verbose`, and `--dry-run`; `attach_tc_mark()` loads TC section `tc_mark`; `attach_xdp_mark()` loads XDP section `xdp_mark`; `flush_*` and `list_*` manage current state.
- Integration/risk/study notes: directly targets `xdp2skb_meta_kern.o` in the same directory and uses `ip`/`tc`; it intentionally avoids libbpf and relies on iproute2 loaders; only one device is handled at a time and tc attachment is ingress-only.

## `sources/bpf-next/samples/bpf/xdp2skb_meta_kern.c`
- Purpose: minimal cooperating XDP/TC sample showing how XDP `data_meta` can communicate a value to later TC ingress processing by transferring it into `skb->mark`.
- Key pieces: `struct meta_info { __u32 mark; }` is stored in `data_meta`; `xdp_mark` reserves metadata with `bpf_xdp_adjust_meta()`, validates space, writes `mark = 42`, and passes the packet; `tc_mark` checks whether metadata exists and sets `ctx->mark` to `42` or fallback `41`.
- Integration/risk/study notes: designed to be loaded by the shell script or manually with iproute2 commands in the comment block; correctness depends on driver support for XDP metadata; TC side must treat absence of `data_meta` as normal because not all ingress packets come from the XDP program.

## `sources/bpf-next/samples/bpf/xdp_adjust_tail_kern.c`
- Purpose: XDP sample that turns oversized IPv4 packets into ICMP “fragmentation needed / packet too big” responses by shrinking tail/head space and synthesizing headers.
- Key pieces: mutable global `max_pcktsz` controls the threshold; `icmpcnt` array counts generated ICMP responses; `handle_ipv4()` trims excess payload with `bpf_xdp_adjust_tail()`, then `send_icmp4_too_big()` prepends new headers, swaps MACs, fills ICMP/IP fields, computes checksums, and returns `XDP_TX`.
- Integration/risk/study notes: driven by `xdp_adjust_tail_user.c`; only IPv4 is handled and the ICMP payload size is fixed; success depends on driver support for head/tail adjustment, and the program uses packet rewriting paths where verifier-sensitive bounds checks matter.

## `sources/bpf-next/samples/bpf/xdp_adjust_tail_user.c`
- Purpose: loader for the XDP “packet too big” sample, optionally overriding max packet size and periodically printing the generated-ICMP counter.
- Key pieces: parses interface/mode/force/timeout/packet-size options, loads `argv[0]_kern.o`, optionally writes the global `.data` variable through map name `xdp_adju.data`, attaches the first program as XDP, queries/stashes `prog_id`, and polls `icmpcnt`.
- Integration/risk/study notes: detach-on-exit is guarded by checking the current attached program ID; the `.data` map name is loader-generated and therefore a naming dependency worth studying if the object or toolchain changes; stats polling assumes key `0` exists in `icmpcnt`.

## `sources/bpf-next/samples/bpf/xdp_fwd_kern.c`
- Purpose: XDP forwarding sample using `bpf_fib_lookup()` and a devmap to implement L3 forwarding in XDP.
- Key pieces: `xdp_tx_ports` is a `BPF_MAP_TYPE_DEVMAP` of allowed egress ifindexes; `xdp_fwd_flags()` parses Ethernet plus IPv4/IPv6, rejects TTL/hop-limit exhaustion, fills `struct bpf_fib_lookup`, checks lookup result, decrements TTL/hop-limit, rewrites MACs from lookup output, and redirects via `bpf_redirect_map()`; `xdp_fwd` and `xdp_fwd_direct` choose normal vs `BPF_FIB_LOOKUP_DIRECT`.
- Integration/risk/study notes: loaded by `xdp_fwd_user.c`; routing behavior depends on kernel FIB, neighbor state, forwarding sysctls, and driver XDP transmit support; the program intentionally falls back to `XDP_PASS` for many lookup failures so the normal stack can resolve neighbors or handle unsupported paths.

## `sources/bpf-next/samples/bpf/xdp_fwd_user.c`
- Purpose: CLI to attach or detach the XDP forwarding sample on one or more interfaces and register them as eligible devmap egress ports.
- Key pieces: `do_attach()` attaches the selected XDP program and inserts `ifindex -> ifindex` into `xdp_tx_ports`; `do_detach()` confirms the currently attached program name matches `<app_name>_prog` before removing it; `-D` selects section `xdp_fwd_direct`, `-S` chooses skb mode, and `-d` switches to detach mode.
- Integration/risk/study notes: depends on `argv[0]_kern.o`, devmap support, and program-name stability; detach intentionally does not clean up the devmap entries; when load fails it explicitly hints about kernels lacking devmap lookup support.

## `sources/bpf-next/samples/bpf/xdp_router_ipv4.bpf.c`
- Purpose: IPv4 XDP router that consults exact-match, ARP, and LPM route maps to rewrite Ethernet headers and redirect packets out via a devmap.
- Key pieces: `lpm_map` stores prefix routes with source MAC, ifindex, metric, and gateway; `arp_table` maps IPv4 next hops to destination MACs; `exact_match` caches /32 routes with direct ARP info; `tx_port` is the devmap; `xdp_router_ipv4_prog()` handles VLAN stripping, counts stats through shared `rx_cnt`, passes ARP, looks up IPv4 routes, resolves MACs, and redirects.
- Integration/risk/study notes: tightly coupled to `xdp_sample` stats infra and `xdp_router_ipv4_user.c` netlink synchronization; it never decrements IP TTL and only handles IPv4 forwarding; ARP miss on a gateway route intentionally falls back to `XDP_PASS` to let the kernel do neighbor discovery.

## `sources/bpf-next/samples/bpf/xdp_router_ipv4_user.c`
- Purpose: user control-plane and stats runner for the IPv4 XDP router sample, keeping BPF route/ARP maps synchronized with kernel netlink state.
- Key pieces: uses generated skeleton `xdp_router_ipv4.skel.h` plus `DEFINE_SAMPLE_INIT(xdp_router_ipv4)`; `monitor_routes_thread()` subscribes to route and neighbor multicast groups, `read_route()` / `read_arp()` translate netlink events into updates for `lpm_map`, `exact_match`, `arp_table`, and `tx_port`; `sample_run()` prints stats while the background thread refreshes control-plane state.
- Integration/risk/study notes: depends on `xdp_sample_user.*`, pthreads, netlink, and the skeleton build flow; route parsing is fairly ad hoc, with binary attributes converted through `sprintf()`/`atoi()` and strong endianness/format assumptions; it subscribes to IPv6 route groups even though the dataplane program is IPv4-only.

## `sources/bpf-next/samples/bpf/xdp_sample.bpf.c`
- Purpose: library-style BPF instrumentation module that attaches to XDP-related tracepoints and records per-CPU/per-device statistics into mmappable maps.
- Key pieces: declares common maps like `rx_cnt`, `redir_err_cnt`, `cpumap_enqueue_cnt`, `cpumap_kthread_cnt`, `exception_cnt`, `devmap_xmit_cnt`, and `devmap_xmit_cnt_multi`; `from_match[]`, `to_match[]`, `nr_cpus`, and `cpumap_map_id` are `const volatile` filters configurable from userspace; tp_btf programs aggregate redirect errors, cpumap activity, exceptions, and devmap xmits with `NO_TEAR_*` updates.
- Integration/risk/study notes: shared by router and likely other XDP samples through the companion headers and userspace framework; it is tracepoint-only and not a packet-processing program itself; stats layout is optimized for mmap-based readers, so map sizing and CPU counts must be coordinated before load.

## `sources/bpf-next/samples/bpf/xdp_sample.bpf.h`
- Purpose: shared BPF-side header for XDP sample programs, providing map typedefs, relaxed read/write helpers, shared includes, and small packet utilities.
- Key pieces: `array_map` typedef standardizes mmappable array maps of `struct datarec`; `READ_ONCE`, `WRITE_ONCE`, `NO_TEAR_ADD`, and `NO_TEAR_INC` are recreated locally to avoid header conflicts with `vmlinux.h`; `swap_src_dst_mac()` offers a small Ethernet helper.
- Integration/risk/study notes: included by `xdp_sample.bpf.c` and XDP dataplane samples like `xdp_router_ipv4.bpf.c`; it hard-codes errno values needed inside BPF C; the relaxed update helpers assume no harmful write concurrency on the same field, which is acceptable for many per-CPU stats paths but should not be generalized blindly.

## `sources/bpf-next/samples/bpf/xdp_sample_shared.h`
- Purpose: cross-boundary stats record definition shared by BPF and userspace XDP sample components.
- Key pieces: `struct datarec` tracks `processed`, `dropped`, `issue`, and either `xdp_pass`/`info`, plus `xdp_drop` and `xdp_redirect`; it is aligned to 64 bytes to reduce false sharing and suit mmap/per-CPU aggregation.
- Integration/risk/study notes: used throughout `xdp_sample.bpf.*` and `xdp_sample_user.*`; field overloading through the union is compact but context-sensitive, so readers must know which map semantics they are interpreting.

## `sources/bpf-next/samples/bpf/xdp_sample_user.c`
- Purpose: reusable userspace framework for XDP samples that sizes/maps stats maps, installs XDP programs, periodically aggregates per-CPU counters, and prints terse or verbose summaries.
- Key pieces: maintains `sample_map[]`, `sample_mmap[]`, installed program descriptors, and `sample_out`; `sample_setup_maps()` sets map sizes before load, `__sample_init()` mmaps maps and prepares signalfd handling, `sample_install_xdp()` attaches programs while tracking IDs, and `sample_run()` uses `timerfd` + `poll()` to collect/print stats; a large set of `stats_get_*` helpers format each counter family.
- Integration/risk/study notes: central dependency for higher-level samples like `xdp_router_ipv4_user.c`; it assumes specific map ordering and semantics across `NUM_MAP`; because it mmaps BPF array maps directly, pre-load map sizing and struct layout stability are part of the ABI.

## `sources/bpf-next/samples/bpf/xdp_sample_user.h`
- Purpose: public userspace header for the XDP sample framework, exposing stats-mask enums, exit codes, helper APIs, and convenience macros for skeleton-based sample initialization.
- Key pieces: `enum stats_mask` defines the selectable metric families; `sample_init_pre_load()` sizes maps and sets `nr_cpus` in rodata; `DEFINE_SAMPLE_INIT(name)` expands into a skeleton-specific tracepoint attachment routine; `safe_strncpy()` provides bounded copies with GCC warning suppression.
- Integration/risk/study notes: this is the glue between generated skeletons and the generic framework in `xdp_sample_user.c`; macro-based attachment assumes skeleton field names match the conventional `progs.*` and `links.*` layout; if skeleton names drift, build-time breakage is expected.

## `sources/bpf-next/samples/bpf/xdp_tx_iptunnel_common.h`
- Purpose: shared key/value definitions for the XDP IP-tunneling sample.
- Key pieces: `struct vip` identifies a service by destination address, destination port, address family, and L4 protocol; `struct iptnl_info` describes source/destination tunnel endpoints, family, and destination MAC; `MAX_IPTNL_ENTRIES` caps configured mappings.
- Integration/risk/study notes: used identically by kernel and userspace halves of the tunnel sample, so this header is an ABI contract; address fields are unions over v4/v6 arrays, making endianness and exact fill rules important when populating maps.

## `sources/bpf-next/samples/bpf/xdp_tx_iptunnel_kern.c`
- Purpose: XDP encapsulation sample that wraps matching IPv4 or IPv6 packets in an outer IPv4/IPv6 tunnel header and transmits them back out with `XDP_TX`.
- Key pieces: `vip2tnl` hash maps service VIP tuples to tunnel metadata; `rxcnt` per-CPU array counts encapsulated packets by protocol; `handle_ipv4()` and `handle_ipv6()` parse the inner L3/L4 headers, look up `struct vip`, expand headroom with `bpf_xdp_adjust_head()`, build outer Ethernet/IP headers, and transmit.
- Integration/risk/study notes: configured by `xdp_tx_iptunnel_user.c`; only exact VIP matches are encapsulated and only v4-in-v4 or v6-in-v6 are supported; checksum handling is manual for IPv4 and absent for inner L4 because the packet is only encapsulated, not modified.

## `sources/bpf-next/samples/bpf/xdp_tx_iptunnel_user.c`
- Purpose: CLI loader/control-plane for the XDP IP-tunnel encapsulation sample.
- Key pieces: parses interface, VIP address/port range, protocol, tunnel source/destination IPs, destination MAC, timeout, and mode flags; populates `vip2tnl` for each port in the range; attaches the XDP program from `argv[0]_kern.o`; polls `rxcnt` and prints per-protocol rates.
- Integration/risk/study notes: depends on the common header for exact key/value layout; detach logic mirrors other XDP loaders by comparing stored `prog_id`; `parse_ports()` mistakenly uses `optarg` internally instead of its `port_str` parameter, which works through current call flow but is a brittle API pattern.

## `sources/bpf-next/samples/cgroup/Makefile`
- Purpose: tiny Kbuild fragment declaring the cgroup sample userspace binaries.
- Key pieces: `userprogs-always-y += cgroup_event_listener memcg_event_listener`; `userccflags += -I usr/include`.
- Integration/risk/study notes: this is build-system glue only; it assumes the parent kernel samples makefiles understand `userprogs-always-y`; no per-target flags or dependencies are expressed here.

## `sources/bpf-next/samples/cgroup/cgroup_event_listener.c`
- Purpose: simple cgroup v1 event listener using `cgroup.event_control` and `eventfd`.
- Key pieces: opens a control file supplied on the command line, derives the sibling `cgroup.event_control` path with `dirname()`, creates an `eventfd`, writes `<efd> <cfd> <args>` registration data, then loops on `read(efd)` and reports threshold crossings until the cgroup disappears.
- Integration/risk/study notes: explicitly targets the old eventfd-based cgroup API, not cgroup v2 `memory.events`; it depends on the caller passing a control-file path rather than a cgroup directory; use of `dirname(argv[1])` relies on mutable path storage and is worth handling more carefully in non-sample code.

## `sources/bpf-next/samples/cgroup/memcg_event_listener.c`
- Purpose: cgroup v2 memory-event monitor using `inotify` on `memory.events`.
- Key pieces: `struct memcg_events` stores current counters plus watch metadata; `read_memcg_events()` parses lines for `low`, `high`, `max`, `oom`, `oom_kill`, and `oom_group_kill`, tracks increases, and optionally prints diffs; `monitor_events()` polls the inotify fd and dispatches to `process_memcg_events()`.
- Integration/risk/study notes: contrasts with the v1 listener by using file-change notification rather than `eventfd`; parsing assumes a fixed counter set and order, so added or reordered counters can produce warnings/errors; cleanup is unreachable in the current infinite-monitor loop.

## `sources/bpf-next/samples/check-exec/Makefile`
- Purpose: Kbuild fragment for the `check-exec` userspace samples.
- Key pieces: builds `inc` and `set-exec`; adds `usr/include` to compile flags; provides convenience `all` and `clean` phony targets that recurse into the top-level kernel build.
- Integration/risk/study notes: this is pure build plumbing; unlike the cgroup Makefile, it also exposes local `all`/`clean` entry points for direct use under `samples/check-exec/`.

## `sources/bpf-next/samples/check-exec/inc.c`
- Purpose: toy script interpreter used to demonstrate `SECBIT_EXEC_RESTRICT_FILE` and `SECBIT_EXEC_DENY_INTERACTIVE`.
- Key pieces: the mini-language supports `?` to read a number from stdin and `+` to increment/print it; `interpret_stream()` first invokes `execveat(..., AT_EMPTY_PATH | AT_EXECVE_CHECK)` on the script fd to ask the kernel whether execution would be allowed, then reads and interprets the script; `main()` decides whether the source is a file, stdin, or inline `-c` text and checks securebits with `prctl(PR_GET_SECUREBITS)`.
- Integration/risk/study notes: used by the `.inc` scripts and `set-exec.c`; it intentionally distinguishes file-based execution from interactive interpretation according to different securebits; it only reads 127 bytes into a fixed buffer and ignores `buffer_size` inside `interpret_buffer()`, so it is clearly a demonstrator, not a general interpreter.

## `sources/bpf-next/samples/check-exec/run-script-ask.sh`
- Purpose: helper shell wrapper that adds the sample directory to `PATH` and executes `script-ask.inc` via its shebang.
- Key pieces: computes `DIR`, extends `PATH`, enables `set -x`, and invokes the script file directly.
- Integration/risk/study notes: meant to exercise the `inc` interpreter in a shell environment; behavior depends on `script-ask.inc` being executable and the current kernel/userspace supporting the securebits behavior under test.

## `sources/bpf-next/samples/check-exec/script-ask.inc`
- Purpose: sample script for the `inc` interpreter that requests a number and then increments it.
- Key pieces: shebang `#!/usr/bin/env inc`, SPDX header comment, then `?` and `+`.
- Integration/risk/study notes: semantics are entirely defined by `inc.c`; content is tiny, but the file matters because it exercises shebang/file execution rather than inline interpretation.

## `sources/bpf-next/samples/check-exec/script-exec.inc`
- Purpose: minimal executable sample script for the `inc` interpreter.
- Key pieces: shebang plus a single `+` command.
- Integration/risk/study notes: functionally identical to `script-noexec.inc` in visible contents, so any behavioral difference must come from file metadata or test harness expectations outside this prompt.

## `sources/bpf-next/samples/check-exec/script-noexec.inc`
- Purpose: alternate minimal script payload for secure-exec tests.
- Key pieces: same visible structure as `script-exec.inc`: shebang and one `+`.
- Integration/risk/study notes: no source-level distinction exists here; the interesting part is likely filesystem mode or how a harness invokes it, which is outside the provided code.

## `sources/bpf-next/samples/check-exec/set-exec.c`
- Purpose: helper that sets one or both exec-restriction securebits and then `execvpe()`s a target command.
- Key pieces: parses `-f` for `SECBIT_EXEC_RESTRICT_FILE` and `-i` for `SECBIT_EXEC_DENY_INTERACTIVE`, always locking the chosen bit; compares current vs desired securebits via `prctl()`, sets them if needed, and then executes the remaining argv.
- Integration/risk/study notes: intended to wrap `inc` or shell invocations in the check-exec samples; once locked, the securebits cannot be relaxed in the same process tree; error messages explicitly hint when the running kernel lacks support.

## `sources/bpf-next/samples/configfs/Makefile`
- Purpose: minimal Kbuild fragment enabling the configfs sample object when `CONFIG_SAMPLE_CONFIGFS` is set.
- Key pieces: `obj-$(CONFIG_SAMPLE_CONFIGFS) += configfs_sample.o`.
- Integration/risk/study notes: source-only build metadata; the actual `configfs_sample.c` implementation is not present in this work item, so this file only shows the config symbol and target object name.
