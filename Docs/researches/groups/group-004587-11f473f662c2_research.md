## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_bpf.c`
- Purpose: negative and positive coverage for classic libbpf TC hook/filter APIs: `bpf_tc_hook_create/destroy`, `bpf_tc_attach/detach/query`, and capability-limited load behavior.
- Important symbols: `LO_IFINDEX` hardcodes loopback; `TEST_DECLARE_OPTS()` builds many malformed `bpf_tc_opts` variants; `test_tc_bpf_basic()` validates attach, replace, query, detach; `test_tc_bpf_api()` exhaustively checks `-EINVAL`/`-EOPNOTSUPP` paths.
- Dependencies: `test_progs.h` assertions, `linux/pkt_cls.h` TC handles, `cap_helpers.h` capability toggling, `test_tc_bpf.skel.h` for `cls` program FD.
- Integration role: user-space contract test for classic TC classifier attach semantics, including auto-filled `prog_id`, replace mode, hook validation, and non-root capability combinations.
- Risks: assumes loopback ifindex `1`; expected errno values are kernel-behavior-sensitive; tests mutate effective caps and require cleanup discipline.
- Study notes: this file is about API semantics, not packet behavior; the only BPF-side requirement visible here is that `skel->progs.cls` loads successfully.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_change_tail.c`
- Purpose: validates a TCX-attached program that changes packet tailroom/length and reports return codes through BSS data.
- Important symbols: `bpf_program__attach_tcx()`, `create_pair()`, `xsend()`, `skel->data->change_tail_ret`; payloads `"Tr"`, `"G"`, `"E"`, `"Z"` drive different expected outcomes.
- Dependencies: `test_tc_change_tail.skel.h`, `socket_helpers.h`, loopback attach via `LO_IFINDEX`.
- Integration role: small end-to-end socket-path regression test proving TCX program execution and that skb tail adjustment success/failure propagates into observable recv lengths and BPF-side status.
- Risks: relies on exact single-byte/two-byte recv behavior and BPF program semantics not shown here; failures can be timing- or kernel-helper-sensitive.
- Study notes: the interesting logic is in the BPF object behind `change_tail`; this C file mostly checks user-visible effects and errno mirroring.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_helpers.h`
- Purpose: shared helpers for TC/TCX selftests.
- Important symbols: `ifindex_from_link_fd()` reads `bpf_link_info.tcx.ifindex`; `__assert_mprog_count()` wraps `bpf_prog_query`; `assert_mprog_count[_ifindex]()` target loopback or explicit ifindex; `tc_skel_reset_all_seen()` zeros BSS flags in `struct test_tc_link`.
- Dependencies: `test_progs.h`, `bpf_link_get_info_by_fd`, `bpf_prog_query`; assumes `struct test_tc_link` layout from `test_tc_link.skel.h`.
- Integration role: centralizes chain-count assertions and BSS reset behavior used heavily by `tc_links.c`, `tc_opts.c`, and `tc_netkit.c`.
- Risks: `loopback` defaults to `1`; `tc_skel_reset_all_seen()` is tightly coupled to one skeleton type and would not generalize without matching BSS layout.
- Study notes: the `bpf_prog_query()` count checks are the main abstraction these tests use to verify attach/detach ordering without parsing `tc` output.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_links.c`
- Purpose: broad coverage of TCX link-based attachment semantics: basic attach, ordered insertion, revision checks, replace/update, invalid option handling, coexistence with classic TC, device deletion cleanup, ingress qdisc cases, and mixed classic/TCX chains.
- Important symbols/config: `bpf_program__attach_tcx()`, `bpf_link__update_program()`, `bpf_link__detach()`, `bpf_prog_query_opts()`, `LIBBPF_OPTS_RESET(optl, ...)`; `ping_cmd` drives actual packet traversal; many helpers parameterize on `BPF_TCX_INGRESS` or `BPF_TCX_EGRESS`.
- Dependencies: `test_tc_link.skel.h` supplies multiple `tc1..tc7` programs and BSS `seen_tc*`; `netlink_helpers.h` builds raw qdisc replace requests; `tc_helpers.h` supplies count/reset utilities; shell `ip`, `tc`, and `ping` are invoked directly.
- Integration role: this is the main user-space spec for the newer TCX link ABI. It validates ordering by both query metadata (`prog_ids`, `link_ids`, `revision`) and real packet execution (`seen_tc*`).
- Risks: very environment-heavy; relies on root/network namespace privileges, working `ip`/`tc`, loopback ifindex `1`, and exact errno/revision behavior. Some cleanup paths intentionally assert transient counts during teardown.
- Study notes: key concepts are relative insertion flags (`BPF_F_BEFORE`, `BPF_F_AFTER`, `BPF_F_LINK`, `BPF_F_ID`), optimistic concurrency via `expected_revision`, and separation between classic TC filter chains and TCX-managed chains.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_netkit.c`
- Purpose: exercises BPF attach/query behavior on `netkit` devices for primary/peer hooks, multiple links, direct `bpf_prog_attach_opts` paths, device scoping, neighbor resolution behavior, packet type handling, and scrub/headroom/tailroom effects.
- Important symbols/config: `create_netkit()` crafts rtnetlink `RTM_NEWLINK` with `IFLA_NETKIT_*`; `send_icmp()` sends marked/prioritized ICMP via `SO_BINDTODEVICE`; constants `NETKIT_HEADROOM`, `NETKIT_TAILROOM`, `MARK`, `PRIO`, scrub flags and mode flags drive assertions.
- Dependencies: `test_tc_link.skel.h` reuses the same test program set and BSS `seen_tc*`; `netlink_helpers.h` builds custom link attrs; `tc_helpers.h` provides query/count helpers; `ip` and `ip netns` commands are used for setup.
- Integration role: extends the TCX-style attach/query model to netkit-specific attach types (`BPF_NETKIT_PRIMARY`, `BPF_NETKIT_PEER`) and device semantics such as peer namespace placement, L2/L3 mode differences, and metadata scrubbing.
- Risks: strongly kernel-feature-dependent because `netkit` and its rtnetlink attrs must exist; uses hardcoded device names and a fixed netns `"foo"`; cleanup failures could leave links/netns behind.
- Study notes: the file is valuable for understanding how new attach types reuse the same libbpf/query patterns while changing device creation, access control, and packet metadata expectations.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_opts.c`
- Purpose: validates the older FD-based `bpf_prog_attach_opts` / `bpf_prog_detach_opts` / `bpf_prog_query_opts` API for TCX attach points, mirroring many scenarios covered by `tc_links.c`.
- Important symbols/config: tests cover basic attach, ordered insertion, revision fencing, replace, invalid flag combinations, prepend/append defaults, device cleanup, mixed FD/link chains, demixed detach rules, detach by position, empty deletes, max-chain depth, and raw `BPF_PROG_QUERY` behavior via `union bpf_attr`.
- Dependencies: `test_tc_link.skel.h` for program FDs and BSS markers; `tc_helpers.h` for chain counting; direct `syscall(__NR_bpf, BPF_PROG_QUERY, ...)` checks kernel ABI beyond libbpf wrappers.
- Integration role: user-space ABI spec for non-link TCX management. It proves that the same ordering/revision model works through plain prog FD attach/detach calls and documents the exact error surface.
- Risks: very sensitive to kernel errno/revision semantics; uses shell `ip`/`ping`; mixing FD-based and link-based attachments makes cleanup ordering important.
- Study notes: this file is especially useful for studying the raw query ABI: double-query sizing pattern, `ENOSPC` on undersized arrays, revision monotonicity, and attach/detach positional flags.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_redirect.c`
- Purpose: end-to-end namespace networking testbed for TC BPF redirects using neighbor redirect, `bpf_fib_lookup`, peer redirect across namespaces, L3 tunnel forwarding, and delivery-time/timestamp propagation.
- Important symbols/config: three namespaces `ns_src/ns_fwd/ns_dst`; IP/MAC constants define topology; `netns_setup_links_and_routes()` builds either veth or netkit forwarding path; `qdisc_clsact_create()` and `xgress_filter_add()` attach programs; `test_connectivity()` runs TCP and ping across IPv4/IPv6.
- Dependencies: heavy use of `network_helpers.h`, `netlink_helpers.h`, namespace helpers, multiple skeletons (`test_tc_neigh_fib`, `test_tc_neigh`, `test_tc_peer`, `test_tc_dtime`), `ip`, `ping`, TUN ioctls, pthreads.
- Integration role: this is the integration test for actual redirected traffic, not just attach metadata. It validates multi-interface TC deployment, namespace switching, tunnel cases, and timestamp/delivery-time visibility through redirected paths.
- Risks: highest environment complexity in this set: namespaces, qdiscs, TUN devices, sysctls, forwarding state, sleeps, pthread isolation, and kernel timestamp behavior. Failures can stem from infrastructure, not only BPF logic.
- Study notes: the file is split cleanly between topology setup, generic TC attach helpers, and scenario-specific tests. The `test_tc_dtime` path is the main ABI-oriented part, checking timestamp propagation across host/fwd ingress/egress priorities.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_custom_syncookie.c`
- Purpose: verifies a TC ingress BPF program handles SYN and ACK packets during local TCP/IPv6 and TCP/IPv4 loopback connection establishment, likely around custom syncookie processing.
- Important symbols/config: `setup_netns()` isolates a netns and enables ECN; `setup_tc()` creates loopback ingress qdisc and attaches `tcp_custom_syncookie`; `create_connection()` does a full connect/accept plus bidirectional message exchange.
- Dependencies: `test_tcp_custom_syncookie.skel.h`, `network_helpers.h`, `cgroup_helpers.h` include is unused in visible code, `ip link set lo up`.
- Integration role: combines tc ingress attachment with real socket traffic and BSS booleans `handled_syn`/`handled_ack` to verify the program observed both handshake phases.
- Risks: cleanup is best-effort via `system("tc qdisc del dev lo clsact")`; setup uses `unshare(CLONE_NEWNET)` and mutable sysctl state inside the new namespace.
- Study notes: the user-space side is intentionally minimal; the handshake semantics live entirely in the attached TC program.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_estats.c`
- Purpose: smoke test that `./test_tcp_estats.bpf.o` can be loaded as a tracepoint program.
- Important symbols: `bpf_prog_test_load(file, BPF_PROG_TYPE_TRACEPOINT, &obj, &prog_fd)` and immediate `bpf_object__close(obj)`.
- Dependencies: only `test_progs.h` and the compiled object file path.
- Integration role: loader regression test, not a behavioral test.
- Risks: extremely thin coverage; it verifies loadability only, not attach/run semantics.
- Study notes: useful as a sentinel for verifier/BTF compatibility issues in the object file.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_hdr_options.c`
- Purpose: comprehensive validation of TCP header option read/write callbacks in sockops/cgroup programs, including normal establishment, non-experimental mode, syncookies, fast open, FIN handling, and miscellaneous callback classification.
- Important symbols/config: expected option structs `exp_*`, stage trackers `hdr_stg`, map FDs `lport_linum_map_fd`/`hdr_stg_map_fd`, `CG_NAME`, `create_netns()`, `sk_fds_connect()` with optional fast open, and `reset_test()` which reinitializes BSS/data expectations.
- Dependencies: `test_tcp_hdr_options.skel.h`, `test_misc_tcp_hdr_options.skel.h`, `test_tcp_hdr_options.h`, cgroup attach via `bpf_program__attach_cgroup`, socket/network helpers, sysctl writes for syncookies/fastopen.
- Integration role: this file is the user-space oracle for option contents and per-socket stage transitions. It correlates BPF map state, BSS captures, and actual TCP handshake/FIN flows.
- Risks: highly stateful; depends on precise kernel TCP behavior for fast open, syncookies, delayed ACKs, and callback ordering. Repeated `unshare(CLONE_NEWNET)` without per-test teardown can complicate debugging.
- Study notes: `check_hdr_and_close_fds()` is the core validator. The `misc()` case also tests packet classification counts (`nr_syn`, `nr_data`, `nr_pure_ack`, `nr_fin`) and rejection behavior around header writes.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_rtt.c`
- Purpose: validates a cgroup sockops BPF program that stores RTT-related TCP socket fields in socket local storage.
- Important symbols: `tcp_rtt_storage` mirrors expected map contents; `wait_for_ack()` polls `TCP_INFO.tcpi_unacked`; `verify_sk()` checks counters plus nonzero `mrtt_us` and `srtt`; `run_test()` attaches `_sockops`, connects, sends one byte, and verifies state after SYN-ACK and first payload ACK.
- Dependencies: `tcp_rtt.skel.h`, `cgroup_helpers.h`, `network_helpers.h`, `BPF_CGROUP_SOCK_OPS`.
- Integration role: lightweight end-to-end proof that sockops callbacks can snapshot transport metrics into a BPF socket storage map and that values evolve across connection phases.
- Risks: uses timing/polling (`usleep(10)` retries) and assumes loopback ACKs arrive quickly; only basic nonzero checks are used for RTT fields.
- Study notes: the visible coverage is intentionally narrow: handshake event count, delivery counters, retransmit counters, and RTT fields, not absolute RTT calibration.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcpbpf_user.c`
- Purpose: functional test for a sockops/cgroup TCP BPF program collecting global counters and exercising callback return paths.
- Important symbols/config: `verify_result()` checks event bitmask, byte counters, segment counters, listen/close counts, sync save state, and window clamp values; `run_test()` sends 1000 bytes client->server and 500 bytes back, then orderly shuts down both ends.
- Dependencies: `test_tcpbpf_kern.skel.h`, `test_tcpbpf.h`, `network_helpers.h`, cgroup attach to `/tcpbpf-user-test`.
- Integration role: validates that the kernel-side BPF program sees expected sockops events over a realistic connection lifecycle and mutates shared BSS globals accordingly.
- Risks: assertions encode exact aggregate counts, so kernel behavior changes in sockops accounting could break the test; all semantics live in the BPF program, not this harness.
- Study notes: the event bitmask is the key summary of callback coverage; the shutdown order is chosen specifically so `bytes_received` and `bytes_acked` stabilize predictably.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_ma.c`
- Purpose: exercises BPF memory allocator behavior through several named subprograms selected from one skeleton.
- Important symbols: `do_bpf_ma_test(name)` opens skeleton, queries BTF for struct IDs named `bin_data_%u` and `percpu_bin_data_%u`, writes those IDs into rodata arrays, enables one target program by name, then loads/attaches and checks `skel->bss->err`.
- Dependencies: `test_bpf_ma.skel.h`, `bpf/btf.h`, `bpf_object__btf()`, `btf__find_by_name_kind()`.
- Integration role: user-space setup glue for allocator tests that depend on dynamically discovering BTF IDs and passing them into BPF via rodata before load.
- Risks: tightly coupled to exact BTF type names generated in the object; failure modes can come from BTF layout mismatches rather than allocator logic.
- Study notes: the notable pattern is runtime BTF ID resolution feeding rodata before load, which is more interesting here than the sleep-based trigger itself.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_smc.c`
- Purpose: validates a BPF-controlled SMC policy test scenario, including UEID setup, isolated netns addressing, and policy-map-based fallback/blocking decisions across several logical links.
- Important symbols/config: optional generic-netlink UEID management on non-s390x (`get_smc_nl_family_id()`, `smc_ueid()`); `setup_netns()` creates loopback aliases; `smc_policy_ip` map keys are `(sip,dip)` and values contain `mode`; `test_topo()` runs four connections and checks `smc_cnt`/`fallback_cnt`.
- Dependencies: `bpf_smc.skel.h`, `network_helpers.h`, `netns_new`, generic netlink APIs, sysctl `/proc/sys/net/smc/hs_ctrl`.
- Integration role: combines BPF map policy with real socket connection attempts to emulate transparent SMC protocol replacement and controlled fallback decisions.
- Risks: depends on kernel SMC support, generic netlink family availability, UEID management permissions, and loopback-based SMC behavior; unsupported environments are explicitly skipped.
- Study notes: the main ABI surface here is not TC but protocol selection/fallback control. The test topology commentary explains why some paths should stay on SMC and others should force fallback.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_syscall_macro.c`
- Purpose: verifies syscall argument extraction helpers/macros, including CO-RE variants and `BPF_KPROBE_SYSCALL`, against `prctl()` and `splice()` invocations.
- Important symbols: expected args `exp_arg1..5`; BSS fields `arg*`, `arg*_core`, `option_syscall`, and `splice_*`; explicit x86_64 exception that `PT_REGS_PARM4(_CORE)` cannot recover arg4 from `cx`.
- Dependencies: `bpf_syscall_macro.skel.h`, kprobe attachment, libc syscalls `prctl()` and `splice()`.
- Integration role: regression test for macro-generated syscall wrappers and architecture-specific argument extraction behavior.
- Risks: partially arch-specific by design; assertions differ on `__x86_64__`. Requires working kprobe attachment and syscall symbol mapping.
- Study notes: the useful takeaway is the contrast between direct syscall arg helpers, CO-RE syscall arg helpers, and the special `BPF_KPROBE_SYSCALL` wrapper.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpffs.c`
- Purpose: filesystem-behavior test for bpffs mounts, iterator debug files, and `renameat2()` semantics across directories and pinned BPF objects.
- Important symbols/config: child process `fn()` unshares mount namespace, mounts tmpfs then two bpffs instances under `TDIR`, reads `maps.debug`/`progs.debug` looking for `"iter"`, creates directories and pins an array map at `/fs1/c`, then tests `RENAME_EXCHANGE` and `RENAME_NOREPLACE`.
- Dependencies: mount namespace operations, bpffs support, `bpf_map_create`, `bpf_obj_pin`, filesystem syscalls.
- Integration role: validates bpffs VFS behavior rather than program execution, especially mixed-object rename semantics and visibility of iterator-backed debug files across multiple mounts.
- Risks: requires mount privileges; cleanup is manual and child-process-based, so stale mounts/directories are possible on abnormal failure.
- Study notes: `read_iter()` is a simple sanity check that bpffs debug iterator files are readable; the rename tests are the real ABI focus.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bprm_opts.c`
- Purpose: verifies a BPF `bprm` hook can toggle `bprm->secureexec`, affecting whether environment variables survive `execve`.
- Important symbols/config: `update_storage()` writes desired `secureexec` value into a task-storage map using a pidfd key; `run_set_secureexec()` forks, stores the flag, then execs `/bin/bash` with `TMPDIR=shouldnotbeset` and interprets exit status `10` vs `20`.
- Dependencies: `bprm_opts.skel.h`, `task_local_storage_helpers.h`, `sys_pidfd_open`, `bpf_map_update_elem`, `execle`.
- Integration role: end-to-end proof that per-task BPF state can influence exec credential setup and observable userspace environment sanitization.
- Risks: depends on `/bin/bash` behavior and dynamic-loader secure execution rules; any mismatch in shell path or environment handling will fail the oracle.
- Study notes: the test is elegant because it converts a kernel `secureexec` bit into a simple process exit-code observation rather than needing deep credential introspection.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_btf_ext.c`
- Purpose: checks that libbpf-exposed line info and func info match the kernel-reported `bpf_prog_info` BTF ext records for a loaded program.
- Important symbols: `subtest_line_func_info()`, `bpf_prog_get_info_by_fd()`, `bpf_program__line_info()`, `bpf_program__func_info()`, count checks against `bpf_program__line_info_cnt()` / `func_info_cnt()`, then `ASSERT_MEMEQ`.
- Dependencies: `test_btf_ext.skel.h`, `btf_helpers.h`, `struct bpf_line_info`, `struct bpf_func_info`.
- Integration role: consistency test between libbpf’s parsed BTF ext metadata and the kernel ABI returned from `BPF_OBJ_GET_INFO_BY_FD`.
- Risks: sensitive to record sizing/count semantics and BTF ext generation details; only one program (`global_func`) is sampled.
- Study notes: this is a pure metadata ABI test, useful when debugging disagreements between skeleton-side symbol/source mapping and kernel-reported line/function info.
