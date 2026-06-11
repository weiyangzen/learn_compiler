## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sock_fields.c`
- Purpose/integration: three `cgroup_skb` programs exercise socket field access on ingress/egress, copy selected `bpf_sock`/`bpf_tcp_sock` fields into globals for user-space inspection, and log failing line numbers into `linum_map`.
- Key symbols/deps/risks: `skcpy`, `tpcpy`, `RET_LOG`, `read_sk_dst_port`, `sk_pkt_out_cnt*` SK_STORAGE maps, and globals like `srv_sa6`, `listen_sk`, `lsndtime`. Depends on `bpf_sk_fullsock`, `bpf_tcp_sock`, `bpf_skc_to_tcp_sock`, cgroup ID helpers, spin locks, and endian helpers; relies on user space preloading server address/storage and on the noted `dst_port` load-width rewrite quirk.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockhash_kern.c`
- Purpose/integration: thin specialization wrapper that builds the shared sockmap test logic as a `BPF_MAP_TYPE_SOCKHASH` variant.
- Key symbols/deps/risks: defines `TEST_MAP_TYPE` and omits `SOCKMAP`, then includes [`test_sockmap_kern.h`](sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_kern.h); behavior is almost entirely header-driven.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_change_tail.c`
- Purpose/integration: `sk_skb` verdict program for sockmap tests that calls `bpf_skb_change_tail()` to trim, grow, or intentionally error based on first payload byte.
- Key symbols/deps/risks: `sock_map_rx` is only map declared; `change_tail_ret` captures helper return for user space. Uses `bpf_skb_pull_data()` before direct access and hard-caps the error case with `BPF_SKB_MAX_LEN`; assumes the first byte is available after pull.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_drop_prog.c`
- Purpose/integration: minimal sockmap program set used to test attach/plumbing where verdict always drops.
- Key symbols/deps/risks: declares three `BPF_MAP_TYPE_SOCKMAP` instances (`sock_map_rx`, `sock_map_tx`, `sock_map_msg`) but the only program returns `SK_DROP` unconditionally; behavior is deterministic and intentionally trivial.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_invalid_update.c`
- Purpose/integration: negative sockops test that attempts to update a sockmap with `skops->sk` through generic `bpf_map_update_elem()`.
- Key symbols/deps/risks: `map` is declared with `__u64` values even though a socket pointer is written; this is clearly aimed at invalid update/type-path validation, not normal runtime behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_kern.c`
- Purpose/integration: thin specialization wrapper that builds the shared sockmap test logic as a `BPF_MAP_TYPE_SOCKMAP` variant.
- Key symbols/deps/risks: defines both `SOCKMAP` and `TEST_MAP_TYPE`, then includes [`test_sockmap_kern.h`](sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_kern.h); all real logic lives in the header.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_kern.h`
- Purpose/integration: main reusable sockmap/sockhash selftest program body; provides parser/verdict, sockops, and multiple `sk_msg` programs parameterized by `TEST_MAP_TYPE` and `SOCKMAP`.
- Key symbols/deps/risks: maps include `sock_map*`, `tls_sock_map`, and array knobs like `sock_apply_bytes`, `sock_bytes`, `sock_skb_opts`, `sock_redir_flags`; programs `bpf_prog1/2/3/4/6/8/9/10` cover redirect, data mutation, cork/apply-bytes, pull/push/pop. Heavily depends on helper semantics (`bpf_sk_redirect_*`, `bpf_msg_*`, `bpf_sock_*_update`); many behaviors are user-space configured via array maps, so invalid knob combinations can intentionally trigger drops or odd rewrites.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_ktls.c`
- Purpose/integration: focused `sk_msg` test for kTLS-related sockmap paths, with one policy-only program and one redirecting program.
- Key symbols/deps/risks: mutable globals (`cork_byte`, `push_start`, `push_end`, `apply_bytes`, `pop_start`, `pop_end`) directly steer helper calls; `prog_sk_policy_redir` always redirects to key `2` in `sock_map`. Helper return values from push/pop/cork are mostly ignored, so tests are about invocation path more than strict error handling.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_listen.c`
- Purpose/integration: exercises listen-socket behavior across `sk_skb`, `sk_msg`, and `sk_reuseport` redirect/select helpers for both sockmap and sockhash.
- Key symbols/deps/risks: globals `test_sockmap` and `test_ingress` switch map type and ingress flag; `verdict_map` counts outcomes by return code, `parser_map` can override parser return. Programs are intentionally generic but stateful, so user space must seed maps and toggle globals consistently.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_pass_prog.c`
- Purpose/integration: simple pass-through sockmap suite used for attach/query tests, plus one ingress redirect case and a clone marker.
- Key symbols/deps/risks: `prog_skb_verdict_clone` sets `clone_called`, `prog_skb_verdict_ingress` redirects to key `1` with `BPF_F_INGRESS`, and parser variants either return `SK_PASS` or `skb->len`. Very little validation; behavior depends almost entirely on attach context.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_progs_query.c`
- Purpose/integration: tiny object for program-query tests with one `sk_skb` and one `sk_msg` verdict program attached to a one-entry sockmap.
- Key symbols/deps/risks: both programs always return `SK_PASS`; value is in section/type presence rather than packet logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_redir.c`
- Purpose/integration: generic redirect selftest that shares logic between skb and sk_msg via `_Generic` macros and a single `DEFINE_PROG` template.
- Key symbols/deps/risks: globals `redirect_type` and `redirect_flags` are user-space control knobs; `verdict_map` counts resulting return codes. If `redirect_type` is not sockmap/sockhash, the program synthesizes a verdict from `redirect_type - __MAX_BPF_MAP_TYPE`, so tests can probe invalid-type paths without changing code.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_skb_verdict_attach.c`
- Purpose/integration: minimal attach test for the `sk_skb/verdict` section spelling.
- Key symbols/deps/risks: one small sockmap and one program returning `SK_DROP`; it is a loader/attachability probe, not a data-path test.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_strp.c`
- Purpose/integration: stream parser/verdict selftest that checks normal, pass-through, and partial-parse behavior.
- Key symbols/deps/risks: `verdict_max_size` gates redirect versus `SK_PASS`; `prog_skb_parser_partial` intentionally returns `0` until 4-byte header is present, then returns fixed frame length `10`. This is tightly coupled to the user-space test protocol described in comments.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_update.c`
- Purpose/integration: TC program that copies a socket looked up from one sockmap into a sockmap and a sockhash, then releases it.
- Key symbols/deps/risks: maps `src`, `dst_sock_map`, `dst_sock_hash`; `copy_sock_map()` uses `bpf_map_lookup_elem()` to get `struct bpf_sock *`, generic `bpf_map_update_elem()` to store it, and `bpf_sk_release()` afterward. Fails closed with `SK_DROP` if either update fails.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_spin_lock.c`
- Purpose/integration: positive spin-lock coverage for hash-map values, cgroup local storage, array-map values, and control-flow around global `.data` locks and subprogram calls.
- Key symbols/deps/risks: `hmap`, `cls_map`, `vqueue`, `lockA`, and programs `bpf_spin_lock_test`, `lock_static_subprog_*`; the first exercises runtime locking and a credit-based virtual queue. Later `tc` programs are verifier-focused lock/subprog patterns; incorrect lock pairing is intentional in neighboring negative tests, not here.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_spin_lock_fail.c`
- Purpose/integration: negative verifier suite for lock identity, lock provenance, and disallowed calls from locked regions.
- Key symbols/deps/risks: `array_map`, `map_of_maps`, global locks `lockA/lockB`, `CHECK(...)` macro-generated programs, and sleepable/global subprogram call cases under `SEC("?tc")`/`SEC("?syscall")`. These programs are meant to be rejected; they deliberately mix lock/unlock on different objects, use kptr/map/global lock sources, and call helpers or globals that violate verifier rules.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_stack_map.c`
- Purpose/integration: wrapper that instantiates a generic queue/stack test body with `MAP_TYPE` set to `BPF_MAP_TYPE_STACK`.
- Key symbols/deps/risks: all behavior comes from `test_queue_stack_map.h`; this file exists to compile the stack flavor only.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_stack_var_off.c`
- Purpose/integration: tracepoint program validating verifier handling of variable-offset stack writes and reads.
- Key symbols/deps/risks: globals `input`, `test_pid`, `probe_res`; `probe()` copies 4 bytes to a local stack buffer, computes `len`/`last`, performs `stack_buf[len] = 42`, then reads `stack_buf[last]`. The comment explains the exact verifier nuance: the variable-offset write suppresses an otherwise-failing uninitialized-stack read check.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_stacktrace_build_id.c`
- Purpose/integration: captures user stack IDs and corresponding build-ID stack traces from a `kprobe`.
- Key symbols/deps/risks: `control_map` can disable capture, `stackid_hmap` records seen stack IDs, `stackmap` is a `BPF_MAP_TYPE_STACK_TRACE` with `BPF_F_STACK_BUILD_ID`, and `stack_amap` stores full `bpf_get_stack()` output by stack ID. Assumes stack IDs fit within the array/hash sizing and silently skips negative IDs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_static_linked1.c`
- Purpose/integration: one half of a static-linking test object, checking that per-object statics, rodata, symbol names, and subprograms remain isolated when linked.
- Key symbols/deps/risks: `static_var1`, `static_var2`, `rovar1`, `var1`, `subprog()`, and `handler1`; comments call out alignment and same-name subprogram reuse across files.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_static_linked2.c`
- Purpose/integration: companion object to `test_static_linked1.c`, with different alignments, globals, and subprog math to validate static linking/symbol coalescing behavior.
- Key symbols/deps/risks: `static_var1/2`, `rovar2`, `var2`, `subprog()`, and `handler2`; license/version symbol names intentionally differ to show name differences do not matter.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs.c`
- Purpose/integration: multi-program/multi-subprogram object stressing BPF function calls, repeated section names, CO-RE relocations, and `bpf_loop()` pseudo-func handling.
- Key symbols/deps/risks: map `array`, subprograms `sub1..sub5`, `get_task_tgid`, globals `res1..res4`, and programs `prog1..prog4`. Comments embed expected arithmetic, making this a precise functional selftest; CO-RE reads from `task_struct` are part of the point.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs_extable.c`
- Purpose/integration: fexit programs for exception-table/subprog coverage when dereferencing a returned pointer and calling `bpf_for_each_map_elem()`.
- Key symbols/deps/risks: `test_array`, `triggered`, callback `test_cb`, and three nearly identical `handle_fexit_ret_subprogs*` programs. Direct volatile dereferences of `ret` and `ret->f_mode` are intentional faultable accesses for extable handling tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs_unused.c`
- Purpose/integration: loader/linker test ensuring unused `__noinline` subprograms do not break object generation.
- Key symbols/deps/risks: `unused1`, `unused2`, and trivial `main_prog`; behavior is intentionally empty.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subskeleton.c`
- Purpose/integration: top-level object for subskeleton/library linking tests, consuming library code and overriding a weak data symbol.
- Key symbols/deps/risks: `rovar1`, `out1`, overriding `var5 = 5`, external `CONFIG_BPF_SYSCALL`, and `lib_routine()`. `handler1` multiplies the library routine result by `rovar1`, so user space can validate linked global/data relocation behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subskeleton_lib.c`
- Purpose/integration: library-style BPF object exposing globals, maps, a weak symbol, an external map reference, and a callable routine used by the subskeleton test.
- Key symbols/deps/risks: `var1..var7`, `map1`, external `map2`, weak `var5`, function pointer `fn_ptr`, and `lib_routine()`. `lib_routine()` updates external `map2` and sums many globals into `libout1`, making this file a relocation/linkage exercise more than a runtime one.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subskeleton_lib2.c`
- Purpose/integration: second library object supplying the `var6` definition and `map2` instance referenced from `test_subskeleton_lib.c`.
- Key symbols/deps/risks: intentionally tiny; it exists to satisfy extern resolution during linking.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sysctl_loop1.c`
- Purpose/integration: cgroup sysctl test that stresses verifier handling of long non-unrolled loops over large stack buffers and long sysctl names.
- Key symbols/deps/risks: `TCP_MEM_LOOPS=28`, `tcp_mem_name`, `is_tcp_mem()`, and `sysctl_tcp_mem()`. The program reads the current sysctl value string, repeatedly parses unsigned longs with `bpf_strtoul()`, and finally compares the first three entries; most of the array is deliberate stress, not meaningful sysctl semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sysctl_loop2.c`
- Purpose/integration: variant of the previous sysctl loop test, using a `noinline` matcher and smaller loop count to vary verifier/codegen shape.
- Key symbols/deps/risks: `TCP_MEM_LOOPS=20`, longer `tcp_mem_name`, `is_tcp_mem()` marked `noinline`, same parsing pattern. Functionally similar but targeted at different verifier/compiler paths.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sysctl_prog.c`
- Purpose/integration: baseline sysctl parser using fully unrolled loops and the real `net/ipv4/tcp_mem` name.
- Key symbols/deps/risks: smaller fixed `tcp_mem[3]`, `MAX_ULONG_STR_LEN=0xF`, `MAX_VALUE_STR_LEN=0x40`, and fully unrolled loops. This is the straightforward comparison point for the larger loop stress variants.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_local_data.c`
- Purpose/integration: syscall program validating access to task-local data through helper wrappers from `task_local_data.bpf.h`.
- Key symbols/deps/risks: local `struct tld_object`, `tld_object_init()`, `tld_get_data()`, and globals `test_value0/1/2`. It checks three present keys and one missing key, returning distinct status codes; behavior depends entirely on the helper/header contract visible by name, not reimplemented here.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_pt_regs.c`
- Purpose/integration: uprobe test comparing `bpf_task_pt_regs(current)` with the actual uprobe `ctx`.
- Key symbols/deps/risks: raw byte arrays `current_regs` and `ctx_regs` sized to `sizeof(struct pt_regs)`, plus `uprobe_res`. Uses `bpf_probe_read_kernel()` because full `pt_regs` layout is not exported through BTF/userspace headers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_under_cgroup.c`
- Purpose/integration: tests new task/cgroup kfuncs from both `tp_btf` and sleepable LSM contexts.
- Key symbols/deps/risks: ksym declarations for `bpf_cgroup_from_id`, `bpf_task_under_cgroup`, task acquire/release, globals `local_pid`, `cgid`, `remote_pid`. `tp_btf_run` acquires the new task and checks whether it belongs under a target cgroup; `lsm_run` validates the current task is under root cgroup during `BPF_LINK_CREATE`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_bpf.c`
- Purpose/integration: minimal TC and TCX attachability probes.
- Key symbols/deps/risks: `cls()` is a dummy `SEC("tc")` program; `pkt_ptr()` in `SEC("tcx/ingress")` performs a simple IP-header bounds check. Coverage is on API/privilege model, not packet transformation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_change_tail.c`
- Purpose/integration: TC ingress analogue of the sockmap change-tail test, but with explicit Ethernet/IP/UDP parsing and restore-on-success for trim/grow paths.
- Key symbols/deps/risks: helpers `parse_ip_header()` and `parse_udp_header()`, global `change_tail_ret`, and payload-byte commands `T/G/E/Z`. Direct packet pointers are only valid after `bpf_skb_pull_data(skb, len)`; non-UDP or malformed packets pass through or drop according to test intent.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_dtime.c`
- Purpose/integration: comprehensive TC delivery-time timestamp propagation test across end-host and forwarding namespaces for TCP/UDP, IPv4/IPv6, and redirect-versus-routing modes.
- Key symbols/deps/risks: large state arrays `dtimes`/`errs`, selector `test`, interface globals `IFINDEX_SRC/DST`, parsing helper `skb_get_type()`, and stage programs `egress_host`, `ingress_host`, `ingress_fwdns_prio100/101`, `egress_fwdns_prio100/101`. Heavy reliance on `skb->tstamp`, `skb->tstamp_type`, and `bpf_skb_set_tstamp()`; comments document expected visibility differences between ingress and egress.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_edt.c`
- Purpose/integration: TC pacing/EDT test that throttles one TCP flow by updating `skb->tstamp` and a hash-map timestamp.
- Key symbols/deps/risks: `flow_map`, `target_rate`, `throttle_flow()`, `TIME_HORIZON_NS`, and `ECN_HORIZON_NS`. The logic drops packets when pacing would exceed horizon and sets CE marks when delay is large; all behavior hinges on a user-space-set `target_rate`, so zero or tiny values would be problematic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_link.c`
- Purpose/integration: TC link/chain behavior test covering multiple ingress/egress programs, packet type mutation, and core reads from `sk_buff->dev`.
- Key symbols/deps/risks: booleans `seen_tc1..seen_tc8`, packet-type globals, `set_type`, and `tc8()` reading `needed_headroom/tailroom`. `tc1`/`tc7` toggle between host and multicast by editing Ethernet destination and `pkt_type`; the rest mostly record execution order and return `TCX_NEXT` or `TCX_PASS`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_neigh.c`
- Purpose/integration: TC neighbor-redirection test that zeroes MAC addresses and uses `bpf_redirect_neigh()` toward source/destination interfaces based on remote endpoint matching.
- Key symbols/deps/risks: helpers `is_remote_ep_v4/v6`, constants for source/destination IPs, interface globals `IFINDEX_SRC/DST`, and validators `tc_chk`, `tc_dst`, `tc_src`. Relies on direct packet parsing and manual L2 rewrite to force neighbor resolution.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_neigh_fib.c`
- Purpose/integration: similar redirect test, but route/neighbor resolution is derived from `bpf_fib_lookup()` instead of hardcoded endpoint checks.
- Key symbols/deps/risks: `fill_fib_params_v4/v6`, `tc_redir()`, and `bpf_redir_neigh` fallback when `BPF_FIB_LKUP_RET_NO_NEIGH`. Success path manually writes resolved MACs before `bpf_redirect()`. Limited parsing: only basic IPv4/IPv6 headers are considered.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_peer.c`
- Purpose/integration: TC peer-redirect selftest covering L2 peer redirect, L3 redirect, and manual Ethernet header construction before peer redirect.
- Key symbols/deps/risks: `IFINDEX_SRC/DST`, fixed `src_mac`/`dst_mac`, and programs `tc_dst`, `tc_src`, `tc_dst_l3`, `tc_src_l3`. `tc_src_l3` prepends an Ethernet header with `bpf_skb_change_head()` and several `bpf_skb_store_bytes()` calls; any failure drops.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_tunnel.c`
- Purpose/integration: large TC tunnel encapsulation/decapsulation matrix covering IPv4/IPv6 outer headers, GRE/UDP/IPIP/VXLAN/MPLS/ETH payload modes, and room adjustment flags.
- Key symbols/deps/risks: core helpers `__encap_ipv4`, `__encap_ipv6`, `encap_ipv6_ipip6`, `decap_internal`, many `SEC("tc")` entry points for each variant, and constants like `VXLAN_UDP_PORT`, `ETH_P_TEB`, `mpls_label`. It is rich in header synthesis and `bpf_skb_adjust_room()` flag combinations; visible risks are narrow parser assumptions and, in `ERSPAN_V1` blocks, apparent use of `index` without local declaration if that branch is enabled.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.c`
- Purpose/integration: custom TCP syncookie implementation at TC ingress that synthesizes SYNACKs for SYNs and validates cookies on ACKs before assigning request sockets.
- Key symbols/deps/risks: `struct tcp_syncookie`, `tcp_load_headers`, `tcp_parse_options`, `tcp_prepare_cookie`, `tcp_handle_syn`, `tcp_handle_ack`, globals `handled_syn/handled_ack`, MSS tables, and siphash-based cookie encoding. This file is packet-rewrite heavy and deliberately test-specific: option parsing is bounded with `bpf_loop(40, ...)`, checksum validation is partial/commented for loopback nuance, and IPv6 cookie hashing uses only part of the address state.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.h`
- Purpose/integration: local support header for the custom syncookie test, providing swap helpers, unaligned accessors, and checksum routines copied/adapted from kernel code.
- Key symbols/deps/risks: `swap`, `swap_array`, `get_unaligned_be16/be32`, `csum_fold`, `csum_tcpudp_magic`, `csum_ipv6_magic`. It is ABI-relevant because the BPF program reimplements checksum math in user-visible object code rather than calling kernel helpers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_estats.c`
- Purpose/integration: verifier-oriented tracepoint test for complex packed-struct writes and control flow while recording mock TCP event metadata into a hash map.
- Key symbols/deps/risks: mocked `sock`, `inet_sock`, and `pt_regs`; packed `tcp_estats_conn_id`; map `ev_record_map`; helpers `unaligned_u32_set`, `tcp_estats_conn_id_init`, `send_basic_event`. Comments explain the precise compiler/verifier pattern being exercised; runtime semantics are secondary.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_hdr_options.c`
- Purpose/integration: sockops-based TCP header-option framework for SYN/SYNACK/FIN/data/nodata cases, including syncookie and fastopen resend logic backed by per-socket storage.
- Key symbols/deps/risks: mutable option globals (`passive_synack_out`, `active_syn_out`, `*_fin_*`, etc.), `hdr_stg_map`, and handlers `handle_hdr_opt_len`, `handle_write_hdr_opt`, `handle_active_estab`, `handle_passive_estab`, `handle_parse_hdr`. Depends heavily on helper APIs `bpf_reserve_hdr_opt`, `bpf_store_hdr_opt`, `bpf_load_hdr_opt`, `bpf_setsockopt`, and macros/types from `test_tcp_hdr_options.h`; the control flow is subtle because callback flags are turned on/off based on syncookie, resend, and fastopen state.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcpbpf_kern.c`
- Purpose/integration: general `sockops` regression test for field reads, inline assembly access patterns, callback flag setting, TCP saved SYN retrieval, socket options, and connection-close stats capture.
- Key symbols/deps/risks: global struct `tcpbpf_globals global`, helper `get_tp_window_clamp()`, and main program `bpf_testcb()`. Several inline asm blocks intentionally read `bpf_sock_ops` fields via raw offsets, making this sensitive to expected BTF/layout contracts used by the test harness.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcpnotify_kern.c`
- Purpose/integration: `sockops` retransmission notification test that updates a result map and emits perf events when retransmit callbacks fire.
- Key symbols/deps/risks: `global_map`, `perf_event_map`, `bpf_testcb()`, and emitted `struct tcp_notifier msg`. The program filters by `TESTPORT` and enables retrans/RTO callbacks on connection events; on retransmit it copies-and-updates map state, then publishes a fixed perf payload.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_time_tai.c`
- Purpose/integration: minimal TC test for `bpf_ktime_get_tai_ns()`.
- Key symbols/deps/risks: `time_tai()` stores one TAI timestamp in `skb->tstamp` and another split across `skb->cb[0..1]`. It validates helper availability and writeability of generic skb scratch fields, not packet forwarding logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tp_btf_nullable.c`
- Purpose/integration: positive/negative `tp_btf` nullable-argument verifier test.
- Key symbols/deps/risks: `handle_tp_btf_nullable_bare1` is annotated `__failure` with an expected null-deref message, while `handle_tp_btf_nullable_bare2` performs the required null check. The value is in verifier diagnostics, not runtime output.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_trace_ext.c`
- Purpose/integration: replacement (`freplace`) target used by tracing-extension tests.
- Key symbols/deps/risks: `test_pkt_md_access_new()` writes `skb->len` into global `ext_called`; it is intentionally tiny because the surrounding tests care about extension attachment and subsequent tracing hooks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_trace_ext_tracing.c`
- Purpose/integration: tracing side of the replacement test, attaching `fentry` and `fexit` to `test_pkt_md_access_new`.
- Key symbols/deps/risks: globals `fentry_called` and `fexit_called` capture `skb->len`; section names depend on the replaced symbol existing in another BPF object.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tracepoint.c`
- Purpose/integration: basic tracepoint attachment smoke test for `sched/sched_switch`.
- Key symbols/deps/risks: defines a local `sched_switch_args` matching the tracepoint format comment and returns `0` unconditionally; correctness is primarily about structure layout and attachability.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_trampoline_count.c`
- Purpose/integration: tiny trampoline-count test object with one `fentry`, one `fmod_ret`, and one `fexit` program against the same kernel function.
- Key symbols/deps/risks: no internal state; meant to verify trampoline bookkeeping across multiple attach types.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tunnel_kern.c`
- Purpose/integration: broad tunnel-helper/kfunc selftest covering GRE, ERSPAN, VXLAN, Geneve, IPIP, IPv6 tunnels, FOU/GUE encap metadata, XFRM state lookup, and XDP-side XFRM access.
- Key symbols/deps/risks: `local_ip_map`, many `*_set_tunnel`/`*_get_tunnel` TC programs, `veth_set_outer_dst`, XFRM globals, and XDP program `xfrm_get_state_xdp()`. It exercises many kernel-facing ABIs (`bpf_skb_set/get_tunnel_*`, `bpf_skb_set/get_fou_encap`, `bpf_skb_get_xfrm_state`, XDP dynptr helpers, ksyms); visible `ERSPAN_V1` branches also appear to use `index` without a local definition.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_unpriv_bpf_disabled.c`
- Purpose/integration: checks behavior relevant to `unprivileged_bpf_disabled`, especially event output and map availability.
- Key symbols/deps/risks: many map types are declared (`array`, `percpu_array`, `hash`, `percpu_hash`, `perfbuf`, `ringbuf`, `prog_array`), but the active logic is just `sys_nanosleep_enter()` emitting to perfbuf and ringbuf when `test_pid` matches. The extra maps exist so the loader/tests can probe object-wide permissions.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_uprobe.c`
- Purpose/integration: uprobe/uretprobe attachment test covering symbol versions, path-qualified specs, generic `SEC("uprobe")`, and on x86 direct `pt_regs` mutation.
- Key symbols/deps/risks: `my_pid`, result globals `test1_result..test4_result`, and x86-only `test_regs_change`/`test_regs_change_ip`. The section strings are ABI-relevant because they encode library path, symbol, and version syntax for libbpf auto-attach.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_uprobe_autoattach.c`
- Purpose/integration: exercises libbpf uprobe auto-attach by symbol name for `/proc/self/exe` and `libc.so.6`, including argument decoding across register counts.
- Key symbols/deps/risks: result globals `uprobe_byname*`, `uretprobe_byname*`, `a[8]`, `test_pid`, and a deliberately non-autoattachable `SEC("uprobe")` program. The first probe uses `BPF_UPROBE` typed arguments plus `PT_REGS_PARM1_CORE(ctx)`; attach semantics live in the section strings.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_urandom_usdt.c`
- Purpose/integration: USDT auto-attach test for executable and shared-library probes, with and without semaphore use.
- Key symbols/deps/risks: `urand_pid` gates counting; each `BPF_USDT` program atomically increments call counters and accumulated buffer-size sums. The important ABI surface is the `SEC("usdt/...")` provider/name spec and the typed USDT argument extraction.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_usdt.c`
- Purpose/integration: broader USDT feature test covering generic/manual attach, cookie retrieval, arg count/size queries, typed `BPF_USDT` wrappers, sibling-addressing edge cases, and x86 instruction-pointer verification.
- Key symbols/deps/risks: globals for `usdt0`, `usdt3`, `usdt12`, `usdt_sib`, and x86 `usdt_executed`. Programs mix direct `bpf_usdt_arg*()` helper usage with typed wrapper arguments; runtime correctness depends on matching probe specs and architecture-specific argument encoding.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_usdt_multispec.c`
- Purpose/integration: companion object linked with `test_usdt.c` to prove `usdt.bpf.h` can be included in multiple source files in one final object.
- Key symbols/deps/risks: reuses external `my_pid`, defines `usdt_100_called`/`usdt_100_sum`, and attaches to `usdt_100`; it is mainly a link/include hygiene test.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_user_ringbuf.h`
- Purpose/integration: shared test ABI header for user ring buffer messaging.
- Key symbols/deps/risks: operation sizes `TEST_OP_64/32`, enum `test_msg_op`, request struct `test_msg`, and result struct `sample`. The enum ordering matters because comments say `TEST_MSG_OP_NUM_OPS` must remain last.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_varlen.c`
- Purpose/integration: tests variable-length string reads and length typing across raw tracepoint and tracepoint variants using both signed and unsigned length variables.
- Key symbols/deps/risks: input buffers `buf_in1/2`, capture gate `test_pid`/`capture`, payload buffers `payload1..4`, and handlers `handler64_unsigned`, `handler64_signed`, `handler32_unsigned`, `handler32_signed`. The point is subtle type handling of `bpf_probe_read_kernel_str()` results, including one intentionally bad read into `payload_bad`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale1.c`
- Purpose/integration: verifier scale test that invokes `jhash()` 90 times in a large macro-expanded loop using `ATTR __attribute__((noinline))` from `test_jhash.h`.
- Key symbols/deps/risks: `balancer_ingress()` advances a byte offset and hashes 14-byte windows while checking bounds. The stress is code size/state explosion, not semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale2.c`
- Purpose/integration: same large verifier-scale pattern as scale1, but with `ATTR __always_inline` and `vmlinux.h` include to change inlining/codegen.
- Key symbols/deps/risks: still 90 `jhash()` calls over 14-byte windows; useful for comparing verifier cost across inlined versus non-inlined helper code.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale3.c`
- Purpose/integration: scale variant with larger header window (`nh_off = 32`) to further increase verifier work per iteration.
- Key symbols/deps/risks: same macro-expanded 90-call structure as scale1, but larger direct packet range means more state/bounds pressure.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_verify_pkcs7_sig.c`
- Purpose/integration: sleepable LSM test for key lookup and PKCS#7 signature verification over user-provided data/signature blobs.
- Key symbols/deps/risks: large array map `data_input` with `struct data`, globals `monitored_pid`, `user_keyring_serial`, `system_keyring_id`, and `BPF_PROG(bpf, ...)`. The program copies a user pointer out of `attr->value`, bounds-checks lengths, builds dynptrs, looks up either a user or system keyring, and calls `bpf_verify_pkcs7_signature()`. Memory footprint is large, and control flow intentionally remaps unexpected errors with `set_if_not_errno_or_zero()`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_vmlinux.c`
- Purpose/integration: validates that `vmlinux.h`-based type info works across tracepoint, raw tracepoint, tp_btf, kprobe, and fentry attachment styles.
- Key symbols/deps/risks: booleans `tp_called`, `raw_tp_called`, `tp_btf_called`, `kprobe_called`, `fentry_called`, and constant `MY_TV_NSEC`. All programs key off a `nanosleep` argument field value, so this is a cross-attach CO-RE/access smoke test.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_wakeup_source.c`
- Purpose/integration: syscall-triggered iterator over kernel wakeup sources using new ksym helpers and a ring buffer for per-source snapshots.
- Key symbols/deps/risks: ringbuf `rb`, ksyms `bpf_wakeup_sources_*`, `bpf_wakeup_sources_get_head()`, and `iterate_wakeupsources()`. It acquires a read lock, walks the list up to `MAX_LOOP_ITER`, derives `struct wakeup_source *` from the embedded list node with CO-RE offsets, computes active-time deltas, and submits `wakeup_event_t` records. The loop is carefully bounded; list layout and ksym availability are critical dependencies.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp.c`
- Purpose/integration: classic XDP IP-in-IP / IPv6-in-IPv6 encapsulation sample used as a selftest target.
- Key symbols/deps/risks: `rxcnt`, `vip2tnl`, helpers `count_tx`, `get_dport`, `set_ethhdr`, `handle_ipv4`, `handle_ipv6`, and `_xdp_tx_iptunnel`. Uses `bpf_xdp_adjust_head()` to prepend an outer IP header and transmit with `XDP_TX`; success depends on user space populating `vip2tnl`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_adjust_tail_grow.c`
- Purpose/integration: XDP tail-growth test that chooses growth offset from packet length to hit multiple buffer-layout and page-size edge cases.
- Key symbols/deps/risks: `bpf_xdp_get_buff_len()`, architecture-specific `tailroom`, and `_xdp_adjust_tail_grow()`. Offsets intentionally include too-large values for failure cases; returning `XDP_TX` versus `XDP_DROP` is the main observable.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_adjust_tail_shrink.c`
- Purpose/integration: XDP tail-shrink test for linear and non-linear buffers.
- Key symbols/deps/risks: uses initial packet size and, for 9000-byte frames, first payload byte to select shrink amount. The program returns `XDP_DROP` on helper failure or bad marker values, otherwise `XDP_TX`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_attach_fail.c`
- Purpose/integration: tracepoint-side capture of XDP link attach failure messages.
- Key symbols/deps/risks: perf event array `xdp_errmsg_pb`, custom tracepoint context with `__data_loc`-encoded `msg`, and `tp__xdp__bpf_xdp_link_attach_failed()`. It decodes the dynamic string offset manually, copies it into a fixed struct, and emits it to perf.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_bpf2bpf.c`
- Purpose/integration: BPF-to-BPF/XDP trampoline test using `fentry/FUNC` and `fexit/FUNC` placeholders over an XDP function with `xdp_buff`-style arguments.
- Key symbols/deps/risks: local CO-RE structs `net_device`, `xdp_rxq_info`, `xdp_buff`, perf event array `perf_buf_map`, and globals `test_result_fentry/fexit`. `trace_on_entry()` emits `meta` through `bpf_xdp_output()`, and both section names depend on external symbol substitution by the test harness.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_context_test_run.c`
- Purpose/integration: tiny XDP context test for metadata handling under `bpf_prog_test_run`.
- Key symbols/deps/risks: reads a `__u32` from `data_meta`, verifies it sits before `data`, then calls `bpf_xdp_adjust_meta(xdp, 4)` and returns the original metadata value. The return code is effectively user-controlled via injected metadata.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_devmap_helpers.c`
- Purpose/integration: verifies that XDP programs attached with expected type `BPF_XDP_DEVMAP` can access `egress_ifindex`.
- Key symbols/deps/risks: `xdpdm_devlog()` computes packet length and logs ingress/egress device IDs with `bpf_trace_printk()`. The file comment is the key study note: without the correct expected attach type, loader verification should fail.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_devmap_tailcall.c`
- Purpose/integration: XDP devmap tail-call test with statically initialized `PROG_ARRAY`.
- Key symbols/deps/risks: `xdp_devmap()` returns `ctx->egress_ifindex`; `xdp_map` is initialized with that program; `xdp_entry()` tail-calls slot `0` and falls back to `0` if the tail call does not happen. This is mostly about loader support for typed prog-array initializers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_do_redirect.c`
- Purpose/integration: stateful XDP/TC redirect-path test that tracks packet metadata and distinguishes XDP-recycled versus skb-converted frames.
- Key symbols/deps/risks: `frame_mark` enum, globals `ifindex_out/in`, `expect_dst`, `pkts_seen_*`, mutable `retcode`, and programs `xdp_redirect`, `xdp_count_pkts`, `tc_count_pkts`. `xdp_redirect()` decrements `retcode` over time and rewrites XDP metadata/payload markers, so tests depend on repeated invocations and precise packet recycling behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_dynptr.c`
- Purpose/integration: dynptr-based rewrite of the XDP tunnel sample, exercising `bpf_dynptr_from_xdp`, slice, slice_rdwr, and write helpers on packet data.
- Key symbols/deps/risks: same map setup as `test_xdp.c`, but `handle_ipv4/6()` use stack buffers and dynptr slices for reads/writes, including explicit `bpf_dynptr_write()` when a writable slice falls back to a stack copy. Good study contrast against direct packet-pointer style.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_link.c`
- Purpose/integration: minimal object containing both XDP and TC programs for link API tests.
- Key symbols/deps/risks: `xdp_handler()` and `tc_handler()` both just return `0`; the point is mixed-program-type presence in one object.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_loop.c`
- Purpose/integration: loop-pragma variant of the XDP tunnel sample, mainly to stress verifier support for `__pragma_loop_no_unroll` checksum accumulation.
- Key symbols/deps/risks: logic mirrors `test_xdp.c`, but the IPv4 checksum loop in `handle_ipv4()` is explicitly not unrolled. Otherwise dependencies and configuration are the same (`rxcnt`, `vip2tnl`).

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_meta.c`
- Purpose/integration: large XDP-to-TC metadata propagation and dynptr/cloning regression suite.
- Key symbols/deps/risks: `META_SIZE`, `test_pass`, `smac_want`, `meta_want`, XDP programs `ing_xdp*`, many TC programs for pointer, dynptr read/write, offset, OOB, clone, and skb-helper preservation cases. The entire file is about ensuring `data_meta..data` survives helper-induced unclone/reallocation and stays readable/writable through multiple access APIs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_noinline.c`
- Purpose/integration: large noinline XDP load-balancer program that stresses code generation, verifier interprocedural analysis, map access, and encapsulation paths.
- Key symbols/deps/risks: custom `jhash` implementation, many structs (`packet_description`, `vip_definition`, `real_definition`, etc.), maps `vip_map`, `lru_cache`, `ch_rings`, `reals`, `stats`, `ctl_array`, and the pipeline `process_l3_headers_*` -> `parse_*` -> `process_packet` -> `encap_v4/v6`. Comments explicitly note compiler-optimization hazards; many flag bits are magic rather than named enums, so reading this file requires tracing bit semantics from use sites.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_pull_data.c`
- Purpose/integration: XDP fragments test covering `bpf_xdp_pull_data()` and some size reporting.
- Key symbols/deps/risks: globals `xdpf_sz`, `sinfo_sz`, `data_len`, `pull_len`; `xdp_find_sizes()` records frame/shared-info sizes, and `xdp_pull_data_prog()` validates initial linear length, pulls more data, then checks a byte at offset `1024`. Behavior assumes test packets/fragments are arranged so that byte should become readable and equal `0xbb`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_update_frags.c`
- Purpose/integration: XDP fragments update test using `bpf_xdp_load_bytes()` and `bpf_xdp_store_bytes()` across fragment boundaries.
- Key symbols/deps/risks: `xdp_adjust_frags()` reads an offset from the first 4 packet bytes, loads 16 bytes from that offset, checks `0xaa` markers, rewrites them to `0xbb`, and returns `XDP_PASS`. It is entirely marker/protocol driven, so malformed offsets are expected failure cases.
