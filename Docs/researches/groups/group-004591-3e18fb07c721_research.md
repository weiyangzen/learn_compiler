## `sources/bpf-next/tools/testing/selftests/bpf/progs/bad_struct_ops.c`
Negative struct_ops fixture: defines two `BPF_PROG` callbacks (`test_1`, `test_2`) and two `.struct_ops.link` instances, `testmod_1` for `struct bpf_testmod_ops` and `testmod_2` for `struct bpf_testmod_ops2`. Depends on `vmlinux.h`, libbpf helper headers, and `bpf_testmod.h`; role is loader/verifier coverage for struct_ops map/type mismatches, with risk concentrated in attachment metadata rather than runtime logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bad_struct_ops2.c`
Minimal failing struct_ops object: one unused `SEC("struct_ops/foo")` function `foo()` and no matching struct_ops map. Its whole role is to test loader rejection of a struct_ops program that lacks attachment information; no runtime dependencies beyond `linux/bpf.h` and `bpf_helpers.h`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bench_bpf_timing.bpf.h`
Shared benchmarking header providing per-CPU sample buffers (`timing_samples`, `timing_idx`), toggles (`batch_iters`, `timing_enabled`), `bench_record_sample()`, and the `BENCH_BPF_LOOP(body, reset)` macro. It depends on BPF timing helpers plus `bpf_may_goto.h`; integration role is reusable timing scaffolding for microbench programs, with main risks being fixed-size buffer assumptions (`BENCH_NR_CPUS`, `BENCH_NR_SAMPLES`) and dependence on a visible `can_loop` symbol in macro users.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bench_local_storage_create.c`
Benchmarks task/socket local-storage creation on fork and socket creation paths using `task_storage_map` and `sk_storage_map`, counting successes in `create_cnts` and failures in `create_errs` gated by `bench_pid`. Depends on tracing/net BTF types and local-storage helpers; integration role is measuring `BPF_LOCAL_STORAGE_GET_F_CREATE` cost/behavior, with study focus on benchmark scoping and atomic counter updates.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bench_sockmap_prog.c`
Sockmap benchmark programs for parser/verdict and sk_msg paths, driven by globals `process_byte`, `verdict_dir`, `dropped`, and `pkt_size`, plus `sock_map_rx`/`sock_map_tx`. Integration role is exercising redirect/pass fast paths for stream and sk_msg hooks; risk is deliberate dependence on user-configured globals and hard-coded key `1`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bind4_prog.c`
IPv4 cgroup bind hook test that validates expected address/port, checks byte/word narrow-load behavior via `load_byte`/`load_word`, exercises socket options (`SO_BINDTODEVICE`, `SO_MARK`, `SO_PRIORITY`, `SO_REUSEPORT`), then rewrites bind target. Depends on `bind_prog.h` and getsockopt/setsockopt helpers; role is ABI/verifier coverage for bind4 hooks, with risk centered on exact test-environment socket/device setup.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bind6_prog.c`
IPv6 counterpart to `bind4_prog.c`: validates a fixed 128-bit destination, checks narrow loads across `ctx->user_ip6[]`, exercises identical socket-option paths, and rewrites the bind address/port. Integration role is IPv6 bind hook coverage; notable risk is strong coupling to expected test addresses and interface names.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bind_perm.c`
Permission-bypass bind hook test: `bind_prog()` returns `1|2` when binding TCP port `111`, indicating allow plus `CAP_NET_BIND_SERVICE` bypass semantics, otherwise plain allow. Small but important integration point for cgroup bind4/bind6 permission handling; main study note is that return bits encode policy beyond simple allow/deny.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bind_prog.h`
Endian-sensitive helper macros `load_byte` and `load_word` used by bind tests to reconstruct scalar values from narrow loads. It has no runtime behavior on its own; its role is verifier/codegen coverage, with portability risk concentrated in compiler `__BYTE_ORDER__` expectations.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bloom_filter_bench.c`
Benchmark fixture for bloom filter, array, and hash maps: drives bulk update/lookup via `bpf_for_each_map_elem`, `bpf_map_push_elem`, `bpf_map_peek_elem`, and mixed bloom+hashmap lookup loops over `rand_vals`. Key knobs are `hashmap_use_bloom`, `count_false_hits`, `value_size`, and `percpu_stats`; risk/study areas are dynamic map sizing from userspace and interpreting hit/drop/false-hit counters correctly.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bloom_filter_map.c`
Functional bloom-filter test using a direct bloom map `map_bloom` and an `ARRAY_OF_MAPS` wrapper `outer_map`, with `check_elem()` verifying `bpf_map_peek_elem()` over `map_random_data`. Integration role is inner-map and direct-map bloom coverage; `error` bit flags are the only observable output.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_cc_cubic.c`
Struct_ops congestion-control sample that wraps existing kernel CUBIC helpers via `__ksym` and implements custom `cong_control`, `tcp_update_pacing_rate()`, and PRR-style `tcp_cwnd_reduction()`, exporting `cc_cubic`. Depends heavily on `bpf_tracing_net.h` TCP layout helpers; role is to validate struct_ops TCP CC via `cong_control`, with risk in reimplementing kernel-side pacing/recovery rules.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_compiler.h`
Compiler abstraction header for loop unroll pragmas across Clang/GCC: `__pragma_loop_unroll`, `_count`, `_full`, `_no_unroll`. Integration role is source-compatibility for tests sensitive to generated loops; risk is entirely toolchain-behavior drift.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_cubic.c`
Larger BPF CUBIC implementation for struct_ops tests, with its own `struct bpf_bictcp`, cubic math (`cubic_root`, `bictcp_update`), Hystart logic, kconfig use (`CONFIG_HZ`), and sockopt probing for `TCP_NODELAY`. Role is near-feature-complete congestion-control logic in BPF, not strict kernel parity; main risks are arithmetic correctness, verifier sensitivity, and deliberate behavioral divergence documented in comments.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_dctcp.c`
BPF DCTCP struct_ops implementation with fallback congestion-control switching, `sk_stg_map` usage, alpha tracking in `struct bpf_dctcp`, CE-state ACK handling, and two exported `tcp_congestion_ops` (`dctcp_nouse`, `dctcp`). Integration role is ECN-aware CC testing plus socket-option recursion/EBUSY cases; study focus is how init path intentionally exercises repeated `TCP_CONGESTION` changes.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_dctcp_release.c`
Tiny struct_ops release-hook test: `dctcp_nouse_release()` switches a socket back to `"cubic"` on release, exported as `dctcp_rel`. Its role is specifically release-callback coverage for TCP congestion ops.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_flow.c`
Custom flow dissector with tail-call program array `jmp_table`, protocol parsers for IPv4/IPv6/GRE/VLAN/MPLS, and state export through `last_dissection`. It is a dense integration test of flow-dissector contexts, tail calls, header parsing, encapsulation flags, and fragmentation behavior; main risks are bounds/offset handling and intentional fallback/drop semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_gotox.c`
Compiler/verifier testbed for indirect jumps (`gotox`) and switch lowering, gated by `__BPF_FEATURE_GOTOX` and exposing many syscall/fentry programs (`one_switch`, `big_jump_table`, `one_map_two_jumps`, etc.). Role is binary-tooling coverage for jump-table maps, section offsets, and transformed instruction arrays; if the feature is absent, dummy stubs preserve skeleton shape.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_hashmap_full_update_bench.c`
Simple benchmark that repeatedly updates `hash_map_bench` via `bpf_loop()` and records elapsed time in `percpu_time`. Key symbols are `MAX_ENTRIES`, `nr_loops`, and `loop_update_callback`; risk is low, but results depend on userspace-configured workload size.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_hashmap_lookup.c`
Lookup benchmark using a dynamically configured hash map, randomized multiword key patching, nested `bpf_loop()` calls, and a ring of per-CPU timing slots. Integration role is measuring lookup scalability across `nr_entries` and `nr_loops`; study note is that only `key[0]` is endian-patched in-program while the remainder is preseeded by userspace.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_array_map.c`
Iterator over array-map elements that writes keys/values to seq output, accumulates `key_sum`/`val_sum`, mirrors values into `hashmap1`, and mutates the iterated value in-place. It exercises `iter/bpf_map_elem`, seq writes, update/lookup helpers, and verifier behavior around readonly ctx pointers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_hash_map.c`
Hash-map iterator with dual modes: a selftest mode that updates/deletes entries and collects sums, and a pretty-print mode matching bpftool-like output; also includes a sleepable dummy iterator. Integration role is validating hash-map iteration semantics, size checks, and RCU access to deleted values.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_link.c`
Minimal `iter/bpf_link` program that emits each `bpf_link.id` to the seq file. Pure iterator-surface coverage; no meaningful internal risk.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_map.c`
Minimal `iter/bpf_map` pretty-printer for map metadata (`id`, `refcnt`, `usercnt`), including an end marker on terminal iteration. Role is validating map iterator context and seq formatting.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_percpu_array_map.c`
Per-CPU array-map iterator that sums keys and per-CPU values by manual stride (`step = 8`) for `num_cpus`. Integration role is verifying percpu map-element layout exposed to iterators; risk/study note is the hard-coded slot stride assumption.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_percpu_hash_map.c`
Per-CPU hash-map analogue of the previous file, summing composite key fields and per-CPU values with the same fixed stride approach. Useful for studying percpu iterator ABI rather than algorithmic behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_sk_storage_helpers.c`
Combines three iterator surfaces around socket local storage: deleting storage in `iter/bpf_sk_storage_map`, populating storage from `iter/task_file` using `bpf_sock_from_file()`, and negating stored TGIDs in `iter/tcp`. Role is helper interoperability coverage across iterator types.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_sk_storage_map.c`
`iter/bpf_sk_storage_map` test that reads/writes values, counts IPv6 sockets, and includes an intentional OOB write variant `oob_write_bpf_sk_storage_map`. Integration role is both positive iterator mutation coverage and negative verifier/bounds testing.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_ipv6_route.c`
IPv6 route iterator pretty-printer using `CONFIG_IPV6_SUBTREES`, nexthop selection, and route/device fields to mimic proc-style output. Integration role is iterator coverage for routing tables; risk is direct dependence on kernel route struct layout and unhandled multipath called out in comments.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_ksym.c`
Kernel-symbol iterator that prints symbol metadata and computes “max size” by subtracting current from previous symbol value, using `last_sym_value` state across iterations. Role is `iter/ksym` coverage plus exported/module symbol formatting; study note is output depends on `iter->show_value` and module-position markers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_map_elem.c`
Very small `iter/bpf_map_elem` program that kernel-reads a `__u32` from `ctx->value` and accumulates `value_sum`. Its role is verifying safe probe-read usage against iterator values.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_netlink.c`
Netlink socket iterator that formats state, groups, memory counters, locks, drops, and inode, with helper `SOCK_INODE()` and selective `bpf_probe_read_kernel()` workarounds. Integration role is procfs-like netlink introspection and verifier coverage for nested kernel structs/container_of patterns.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_setsockopt.c`
`iter/tcp` program that finds selected IPv6 listening/established sockets and flips their congestion control from `"bpf_cubic"` to configurable `dctcp_cc`, optionally returning early on random retries. Depends on `bpf_skc_to_tcp_sock`, getsockopt/setsockopt helpers, and global port selectors; main risk is test-specific socket matching logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_setsockopt_unix.c`
`iter/unix` program that identifies a specific autobound abstract UNIX socket by `sun_path`, then runs a table of `SO_SNDBUF` set/get test cases and records observed values. Integration role is UNIX-socket getsockopt/setsockopt iterator coverage; risk lies in address matching and the expectation that all cases are supported in order.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_sockmap.c`
`iter/sockmap` program that counts elements/sockets and mirrors entries from `sockmap`/`sockhash` iteration into destination `dst`, deleting absent sockets. It primarily tests iterator key handling and safe use of copied stack keys with map helpers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_btf.c`
`iter/task` sleepable-style BTF pretty-printer using `bpf_seq_printf_btf()` and `bpf_core_type_id_kernel(struct task_struct)`, tracking successes and benign `-ERANGE` cases. Role is BTF pretty-print capability testing gated by `__builtin_btf_type_id`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_file.c`
`iter/task_file` printer that counts files for a target TGID, tracks unique TGIDs, and emits one line per task/file/FD. Integration role is basic task-file iteration semantics plus per-iteration state retention.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_stack.c`
Two `iter/task` programs around task stacks: one prints kernel stacks with `%pB`, the other verifies user-stack capture and seq-write bounds refinement using `bpf_get_task_stack()`. Role is stack helper coverage; major study point is verifier precision around returned stack length.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_vmas.c`
`iter/task_vma` proc-maps-style dumper filtering by `pid`, formatting permissions, offsets, device/inode, and `bpf_d_path()` output, with `one_task` consistency checks. Integration role is VMA iteration and path extraction; risk is dependence on path buffer size and exact target-task selection.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_tasks.c`
Contains a normal and a sleepable `iter/task` program: the first counts known/unknown TIDs and prints TGID/PID, while the second exhaustively tests `bpf_copy_from_user_task()` and `_str()` across invalid pointers, exact/truncated/padded strings, and page-boundary cases. This file is a concentrated helper-behavior testbed with many global pass/fail counters.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_tcp4.c`
Proc-like TCPv4 socket iterator that converts jiffies to user clock ticks, distinguishes established/timewait/request sockets, reads inode numbers, and prints status/queues/timers/cwnd info. Integration role is deep TCP iterator ABI coverage; risk is direct struct-layout dependence and proc-format emulation complexity.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_tcp6.c`
IPv6 equivalent of the TCP4 iterator with analogous helpers and formatting for 128-bit addresses. Same role and risks, but specific to `tcp6_sock`/IPv6 timewait/request layouts.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern1.c`
Thin wrapper defining `START_CHAR 'a'` before including `bpf_iter_test_kern_common.h`. Role is generating one variant of a shared iterator-output fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern2.c`
Same shared iterator fixture as kern1, but with `START_CHAR 'A'`, producing an uppercase variant for test differentiation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern3.c`
Minimal `iter/task` program that writes each task’s `tgid` as raw bytes via `bpf_seq_write()`. Role is barebones iterator output coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern4.c`
`iter/bpf_map` test that selectively tracks two map IDs, records sequence numbers/access counts, optionally returns early via `ret1`, and fills the seq buffer `print_len` times. Integration role is seq-buffer retry/rewind behavior and iterator restart semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern5.c`
Negative iterator test performing an out-of-bounds read past `struct key_t` in `ctx->key`. Role is verifier rejection coverage for map-element key bounds.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern6.c`
Negative iterator test reading `ctx->value - 4`, i.e. a negative offset from the map value pointer. Its entire purpose is verifier failure coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern_common.h`
Shared iterator implementation: declares GPL license, global `count`, and `dump_task()` that emits four successive characters from `START_CHAR`. Integration role is code-sharing for kern1/kern2 variant outputs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_udp4.c`
Proc-style UDPv4 iterator that prints socket addresses, queues, inode, refcount, pointer, and drop counters while filtering out IPv6 sockets. Integration role is `iter/udp` coverage for UDPv4 sockets.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_udp6.c`
IPv6 UDP iterator analogous to UDP4, using `bpf_skc_to_udp6_sock()` and wide address formatting. Same role, with risk limited to kernel layout assumptions.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_unix.c`
UNIX-socket iterator that prints refcount/state/type/path, handles abstract names by escaping embedded NULs as `@`, and updates a sockmap to test deadlock safety. Integration role is UNIX iterator formatting plus map-helper interaction under iteration.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_vma_offset.c`
Task VMA iterator that counts unique TGIDs and computes file offset for a configured `address` within a target `pid`’s VMA range, printing `"OK"` when found. Integration role is validating offset math from `vm_start`/`vm_pgoff` and page-shift configuration.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_loop.c`
Comprehensive `bpf_loop()` test suite: basic summing callback, NULL ctx, invalid flags, nested loops, non-constant callback selection, and stack-preservation checks via `map1`. Key observables are `nr_loops_returned`, `g_output`, and `err`; this file is mainly about helper semantics and verifier/inline correctness.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_loop_bench.c`
Tiny benchmark repeatedly nesting `bpf_loop()` and counting `hits`. Role is raw loop-helper throughput measurement.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_misc.h`
Large shared test-annotation header defining BTF decl tags for expectations (`__success`, `__failure`, `__msg`, `__retval`, arch gating, load mode, stdout/stderr matching, etc.), plus misc utility macros and arch-specific `SYS_PREFIX`. This is core test-loader metadata infrastructure rather than runtime code; many fixtures rely on it to express verifier/JIT expectations.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_mod_race.c`
Race reproducer for module-lifetime vs BTF/kfunc acquisition: configurable blocking in `widen_race`, state tracking with `bpf_blocking`, and observation of `btf_try_get_module` through `res_try_get_module`. Integration role is validating `try_get_module_live` style fixes under module init/free races.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_nop_bench.c`
Single syscall benchmark program using `BENCH_BPF_LOOP(0, ({}))` to measure framework overhead for an empty body. Depends entirely on the shared timing header.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_qdisc_common.h`
Shared qdisc helpers/constants: transmit result codes, `private(name)` section-placement macro, `qdisc_skb_cb()`, and `qdisc_pkt_len()`. Integration role is common ABI glue for BPF qdisc struct_ops implementations.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_qdisc_fail__incompl_ops.c`
Deliberately incomplete `Qdisc_ops` definition named `test`, providing enqueue/dequeue/reset/destroy but omitting init and likely other required semantics. Role is negative struct_ops registration coverage for qdisc support.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_qdisc_fifo.c`
Simple FIFO qdisc implemented with `bpf_list_head`, per-instance private data sections, `bpf_obj_new`, kptr exchange, backlog/qlen accounting, and reset-time drain/free. Integration role is baseline qdisc struct_ops sample; main risks are list lifetime and consistent backlog updates.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_qdisc_fq.c`
Large fair-queueing qdisc implementation using global flow maps, refcounted flow objects, rbtree-ordered packet queues and delayed-flow trees, new/old flow lists, watchdog scheduling, GC, and per-flow credits. It is a substantial systems test of BPF qdisc infrastructure, kptr/refcount/list/rbtree primitives, and scheduling logic; study focus should be on shared-global-state caveats, throttling transitions, and cleanup paths.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_smc.c`
SMC-related hooks: counts releases and fallback switches, forces `update_socket_protocol` return to `IPPROTO_SMC` when allowed, and exports a struct_ops `linkcheck` policy object that decides whether to set SMC TCP options based on `smc_policy_ip`. Integration role is SMC handshake/policy extensibility coverage, with risk in dependence on local preserve-access-index struct mirrors.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_syscall_macro.c`
Macro-validation program for syscall register extraction: compares `PT_REGS_PARM*_SYSCALL` access from a kprobe on `sys_prctl` with strongly typed `BPF_KSYSCALL(prctl_enter)`/`splice_enter` hooks, storing all observed args in globals. Role is ABI/tooling coverage for syscall wrapper macros across arch-specific `SYS_PREFIX`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_tcp_nogpl.c`
Minimal non-GPL struct_ops TCP congestion-control object with license `"X"` and only `.init`. Its role is license enforcement/loader behavior for struct_ops TCP programs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_test_utils.h`
Small utility header exposing `clobber_regs_stack()` to dirty registers/stack through `bpf_strtoul()` and `__sink()`. Used where tests need to stress register liveness or stack state.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_tracing_net.h`
Major compatibility header for network/TCP BPF tests: defines socket/TCP constants, field aliases for kernel structs, helper wrappers like `inet_csk()`, `tcp_sk()`, `tcp_in_slow_start()`, and arch-independent macros like `tcp_jiffies32`. It is foundational glue for many networking selftests; study it first when tracing field accesses.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bprm_opts.c`
LSM hook `secure_exec` that uses task local storage `secure_exec_task_map` and `bpf_bprm_opts_set()` to set `BPF_F_BPRM_SECUREEXEC` on exec. Role is validating bprm option mutation based on per-task state.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays.c`
Minimal CO-RE type fixture: includes `core_reloc_types.h` and takes `struct core_reloc_arrays` by value in `f()`. No runtime logic; role is BTF emission/relocation test scaffolding.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___diff_arr_dim.c`
Same fixture pattern for `struct core_reloc_arrays___diff_arr_dim`; the variant name indicates an array-dimension compatibility case encoded in external type definitions.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___diff_arr_val_sz.c`
Stub fixture for `struct core_reloc_arrays___diff_arr_val_sz`, used only to materialize BTF for that named CO-RE scenario.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___equiv_zero_sz_arr.c`
BTF-only fixture for `struct core_reloc_arrays___equiv_zero_sz_arr`; role is relocation compatibility coverage around zero-size-array equivalence.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___err_bad_signed_arr_elem_sz.c`
Error-case CO-RE fixture for `struct core_reloc_arrays___err_bad_signed_arr_elem_sz`; runtime is empty, test intent is conveyed by the type name.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___err_bad_zero_sz_arr.c`
Analogous error-case fixture for the `bad_zero_sz_arr` array relocation scenario.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___err_non_array.c`
CO-RE stub for a “non-array” mismatch case; it exists only to force BTF generation for that type variant.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___err_too_shallow.c`
Stub fixture for the “too shallow” arrays relocation error case.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___err_too_small.c`
Stub fixture for the “too small” arrays relocation error case.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___err_wrong_val_type.c`
Stub fixture for a wrong-array-value-type CO-RE mismatch.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_arrays___fixed_arr.c`
Stub fixture for a fixed-array relocation variant.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_bitfields.c`
BTF-only fixture for `struct core_reloc_bitfields`; role is bitfield relocation coverage via emitted type info.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_bitfields___bit_sz_change.c`
Variant fixture for bitfield-size-change compatibility.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_bitfields___bitfield_vs_int.c`
Variant fixture for bitfield-versus-integer compatibility behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_bitfields___err_too_big_bitfield.c`
Error-case fixture for an oversized bitfield relocation mismatch.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_bitfields___just_big_enough.c`
Boundary-case fixture for a “just big enough” bitfield relocation scenario.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_enum64val.c`
BTF fixture for 64-bit enum-value relocation tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_enum64val___diff.c`
Variant fixture for differing 64-bit enum values.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_enum64val___err_missing.c`
Error-case fixture for missing 64-bit enum values.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_enum64val___val3_missing.c`
Boundary fixture where a specific 64-bit enum member is absent, per its name.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_enumval.c`
BTF fixture for standard-width enum relocation tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_enumval___diff.c`
Variant fixture for changed enum values.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_enumval___err_missing.c`
Error-case fixture for missing enum members.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_enumval___val3_missing.c`
Variant fixture with one named enum value omitted.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_existence.c`
Minimal existence-relocation fixture for `struct core_reloc_existence`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_existence___minimal.c`
Reduced/minimal existence-relocation variant.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_existence___wrong_field_defs.c`
Existence-relocation variant whose type name suggests wrong field definitions.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_flavors.c`
CO-RE flavor fixture used to test type-name flavoring behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_flavors__err_wrong_name.c`
Error-case flavor fixture for wrong-name matching.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_ints.c`
Integral-type relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_ints___bool.c`
Variant fixture centered on boolean/int compatibility.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_ints___reverse_sign.c`
Variant fixture for sign-reversal compatibility.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_misc.c`
Multi-function BTF fixture materializing three miscellaneous CO-RE types: `core_reloc_misc___a`, `___b`, and `core_reloc_misc_extensible`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_mods.c`
Type-modifier relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_mods___mod_swap.c`
Modifier-swap variant fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_mods___typedefs.c`
Typedef-focused modifier relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting.c`
Nested-struct relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___anon_embed.c`
Anonymous-embedded nesting variant fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___dup_compat_types.c`
Fixture materializing several duplicate-but-compatible nested type variants (`f1`, `f2`, `f3`).

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_array_container.c`
Error-case nesting fixture where an array container mismatch is implied by the name.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_array_field.c`
Error-case nesting fixture for an array-field mismatch.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_dup_incompat_types.c`
Fixture materializing duplicate-but-incompatible nested types.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_missing_container.c`
Error-case fixture for a missing nested container.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_missing_field.c`
Error-case fixture for a missing nested field.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_nonstruct_container.c`
Error-case fixture for non-struct container mismatch.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_partial_match_dups.c`
Fixture exposing two partial-match duplicate types for ambiguous nesting behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_too_deep.c`
Error-case fixture for too-deep nesting.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___extra_nesting.c`
Variant fixture for extra nesting depth.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___struct_union_mixup.c`
Variant fixture for struct/union nesting mixup behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_primitives.c`
Primitive-type relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_primitives___diff_enum_def.c`
Primitive relocation variant involving enum-definition differences.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_primitives___diff_func_proto.c`
Primitive relocation variant for function-prototype differences.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_primitives___diff_ptr_type.c`
Primitive relocation variant for pointer-type differences.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_primitives___err_non_enum.c`
Error-case primitive fixture for non-enum mismatch.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_primitives___err_non_int.c`
Error-case primitive fixture for non-int mismatch.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_primitives___err_non_ptr.c`
Error-case primitive fixture for non-pointer mismatch.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_ptr_as_arr.c`
Pointer-as-array relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_ptr_as_arr___diff_sz.c`
Size-difference variant for pointer-as-array relocation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_size.c`
Type-size relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_size___diff_offs.c`
Size-relocation variant where offsets differ.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_size___diff_sz.c`
Size-relocation variant where sizes differ.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_size___err_ambiguous.c`
Ambiguous size-relocation fixture that materializes two conflicting types in one prototype.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_type_based.c`
Type-based CO-RE relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_type_based___all_missing.c`
Variant fixture where all targets are missing, per naming.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_type_based___diff.c`
Difference-case type-based relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_type_based___diff_sz.c`
Size-difference variant for type-based relocation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_type_based___fn_wrong_args.c`
Type-based relocation variant focused on wrong function arguments.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_type_based___incompat.c`
Incompatibility-case type-based relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_type_id.c`
CO-RE type-ID relocation fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__core_reloc_type_id___missing_targets.c`
Type-ID relocation variant with missing targets.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__stack_arg_precision.c`
Feature-gated helper fixture for stack-argument kfunc calls: on supported arch/features it defines `subprog_call_mem_kfunc()` with an 8-byte stack buffer passed to `bpf_kfunc_call_stack_arg_mem()`, otherwise a stub. Role is verifier precision around stack-argument size/range tracking.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__verifier_stack_arg_order.c`
Feature-gated fixture exporting several subprograms (`subprog_bad_order_6args`, `subprog_call_before_load_6args`, `subprog_bad_ptr_7args`) used by external verifier tests for stack-argument ordering and pointer placement. No runtime logic beyond simple arithmetic/stubs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_data.c`
Pure C/BTF data model fixture defining structs, unions, typedefs with intentionally colliding names (`S`, `U`, `S1`, etc.) and a `root_struct`. Role is BTF encoding/namespacing coverage, not executable behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_bitfields.c`
BTF-to-C dumper golden test for bitfield rendering, embedding expected-output comments alongside representative source definitions. Integration role is tooling regression coverage for dumper reconstruction of bitfield syntax, padding, and enum backing.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_multidim.c`
Golden test for dumper output of multidimensional arrays, pointer arrays, and function-pointer arrays. The executable `f()` is trivial; the expected-output block is the real artifact.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_namespacing.c`
Golden test ensuring the dumper respects independent C namespaces across struct/union/enum tags, typedefs, and enum values without spurious renaming. Study it for name-collision expectations.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_ordering.c`
Golden test for topological ordering of dependent types in generated C output, especially forward declarations and container-like structs. Integration role is dumper dependency sorting coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_packing.c`
Golden test for when the dumper should emit `__attribute__((packed))`, including nested packed structs/unions and alignment edge cases. Main study note is that source definitions may differ from expected normalized output.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_padding.c`
Golden test for implicit/explicit padding emission, cache-line spacing, zero-width bitfields, and packed/nested corner cases. It is primarily a specification for dumper normalization behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_syntax.c`
Broad golden test for C syntax reconstruction from BTF: enums, typedef chains, complex pointers, function pointers, anonymous inline types, embedded structs/unions, and floating-point fields. This is the highest-surface dumper syntax reference in the set.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_ptr.h`
Header that temporarily renames `btf_ptr` symbols from `vmlinux.h`, then redefines a local `struct btf_ptr` and associated flag enum. Role is avoiding naming conflicts while testing BTF pointer pretty-printing/APIs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag.c`
Small fixture for BTF type tags: conditionally defines `__tag1`/`__tag2`, a tagged pointer field in `struct btf_type_tag_test`, and a no-op fentry program `sub`. Role is presence/absence coverage for compiler-emitted BTF type-tag metadata.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag_percpu.c`
Tests BTF type-tag handling around percpu pointers: two fentry programs reading fields from custom testmod types, plus TP-BTF programs that access `cgroup->self.rstat_cpu` directly and via `bpf_per_cpu_ptr()`. Integration role is verifying correct typing and helper usage for percpu-tagged kernel pointers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag_user.c`
User-pointer type-tag test using testmod fentry hooks and `__sys_getsockname` to read a user `sockaddr`/length. Role is validating BTF typing for user-address-space pointers as exposed to tracing programs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cb_refs.c`
Reference-tracking tests around callbacks and kfunc refs: `underflow_prog`, `leak_prog`, `nested_cb`, and `non_cb_transfer_ref` intentionally stress acquire/release accounting across `bpf_for_each_map_elem()` callbacks and map kptr exchange. Integration role is verifier/lifetime correctness for callback frames.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cg_storage_multi.h`
Tiny shared header defining `struct cgroup_value { egress_pkts, ingress_pkts; }` for multi-program cgroup-storage tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cg_storage_multi_egress_only.c`
Single egress cgroup-storage user that increments `egress_pkts` and `invocations` via `bpf_get_local_storage()`. Role is isolated storage-sharing behavior for one attached program.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cg_storage_multi_isolated.c`
Three-program variant (`egress1`, `egress2`, `ingress`) using the same typed cgroup-storage map to test per-attach isolation/coordination semantics. Outputs are shared counters and storage fields.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cg_storage_multi_shared.c`
Shared-storage variant where the cgroup storage map’s key type is `__u64` instead of `struct bpf_cgroup_storage_key`, otherwise mirroring the isolated case. Role is testing shared attachment behavior under a different map declaration pattern.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_ancestor.c`
TC program that logs ancestor cgroup IDs for UDP packets matching `dport`, storing four levels in `cgroup_ids[]` via `bpf_skb_ancestor_cgroup_id()`. Role is ancestor lookup coverage and CO-RE casting of `skb->sk` to `struct sock`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_getset_retval_getsockopt.c`
`cgroup/getsockopt` tests around `bpf_get_retval()`/`bpf_set_retval()`: `get_retval`, `set_eisconn`, and `clear_retval`, with `page_size` guarding large optvals. Integration role is hook return-value propagation semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_getset_retval_hooks.c`
Macro-generated collection of optional-hook programs that round-trip `bpf_get_retval()` into `bpf_set_retval()`. This is metadata-driven coverage for many hook types defined externally in `cgroup_getset_retval_hooks.h`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_getset_retval_setsockopt.c`
`cgroup/setsockopt` counterpart to the getsockopt file, with programs testing observation of inherited retval and setting `-EUNATCH`/`-EISCONN`/legacy EPERM-style denial. Main study point is that returning `0` vs `1` interacts with set-retval semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_hierarchical_stats.c`
Implements hierarchical attach counters using a percpu hash for local state, a global hash for aggregated state, TP-BTF hook `counter`, flush hook `flusher` tied to `css_rstat_updated`/`css_rstat_flush`, and a sleepable cgroup iterator dumper. Role is advanced cgroup stats propagation coverage, with risk in manual pending-delta aggregation logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_iter.c`
Simple cgroup iterator that prints a prologue, each cgroup ID, and an epilogue, with optional early termination via `terminate_early` or `terminal_cgroup`. Role is baseline iteration-order/termination behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_iter_memcg.c`
Sleepable cgroup iterator that resolves `mem_cgroup` from `cgrp->self`, flushes stats, and stores several page/vm counters into `memcg_query` in `.data.query`. Integration role is memcg helper/kfunc coverage and cross-check of BPF-readable memcg stats.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_mprog.c`
Four trivial `cgroup/getsockopt` programs returning `1`. Role is multi-program attach/order/plumbing coverage rather than behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_preorder.c`
Four trivial cgroup getsockopt programs (`child`, `child_2`, `parent`, `parent_2`) that append marker bytes into `result[]`. Integration role is verifying execution order across cgroup hierarchy/program attachment preorder.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_read_xattr.c`
Helper-heavy cgroup xattr test using `bpf_cgroup_from_id`, `bpf_cgroup_read_xattr`, CSS iteration, ancestor lookup, sleepable vs non-sleepable LSM hooks, and embedded `bpf_misc.h` annotations for expected verifier outcomes. Study focus is trusted cgroup pointer lifetime and the explicit RCU requirement for sleepable CSS iteration.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_skb_direct_packet_access.c`
Minimal ingress cgroup_skb program that stores `skb->data_end` in a global. Its role is direct-packet-access field exposure coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_skb_sk_lookup_kern.c`
Ingress cgroup_skb program parsing IPv6/TCP headers, reconstructing a reverse tuple, looking up the peer via `bpf_sk_lookup_tcp()`, and checking equality of current and ancestor cgroup IDs. Integration role is combining packet parsing with socket lookup and cgroup lineage helpers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_storage.c`
Contains a normal cgroup-storage counter/drop program and an OOB reproduction path `trigger_oob` that uses a 4-byte cgroup-storage value as input to `bpf_map_update_elem()` on an LRU percpu hash, relying on long-copy rounding. Integration role is both basic storage functionality and a targeted memcpy-size bug reproducer.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_tcp_skb.c`
State-machine checker for TCP packet direction and flags across cgroup_skb ingress/egress hooks, covering server/client connect and close paths via global `g_sock_state`, `g_unexpected`, and `g_packet_count`. Role is validating observed packet sequences against socket state transitions; study note is that all logic depends on the externally defined enum values in `cgroup_tcp_skb.h`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_kfunc_common.h`
Shared cgroup-kfunc helpers and map definitions: `__cgrps_kfunc_map`, prototypes for acquire/release/ancestor/from_id/RCU kfuncs, plus helpers to insert/look up acquired cgroups in the map. This header underpins both success and failure cgroup-kfunc verifier tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_kfunc_failure.c`
Collection of annotated negative tests for cgroup kfuncs: untrusted/null/frame-pointer/trusted-walked acquire, unreleased refs, illegal release of untrusted or unacquired pointers, and RCU misuse. The `__failure`/`__msg` tags are the critical configuration here; runtime logic exists only to trigger verifier diagnostics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_kfunc_success.c`
Positive cgroup-kfunc tests gated to a target `pid`, covering acquire/release of tracepoint arguments, leaving acquired refs in a map, `bpf_kptr_xchg`, RCU-protected map get, ancestor traversal, and `bpf_cgroup_from_id`, plus a `syscall` program `test_cgrp_from_id_ns`. Role is validating trusted/reference-carrying cgroup pointer flows.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_attach_cgroup.c`
Cross-hook cgroup local-storage test: `connect6` populates `socket_cookies`, `sockops` updates the same cgroup storage on connect callback, and `fexit/inet_stream_connect` adds a tracing-side marker. Study focus is that storage is keyed by the socket’s attached cgroup and correlated through `bpf_get_socket_cookie()`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_negative.c`
Negative local-storage program attempting `bpf_cgrp_storage_get()` on a `task_struct *` cast to `struct cgroup *`. Role is verifier rejection for invalid owner types.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_recursion.c`
Tests recursion/safe reentry around cgroup local-storage updates using two maps (`map_a`, `map_b`) and both default cgroup and cgroup1 lookup paths. Integration role is ensuring internal storage-update hooks don’t recurse incorrectly when storage is touched from tracing hooks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_sleepable.c`
Sleepable local-storage testbed: iterator-based creation, sleepable fentry access with and without explicit RCU, cgroup1 lookup via kfunc, and `fexit/bpf_local_storage_update` error capture. Main study note is the trust model difference between sleepable trace-RCU and explicit RCU critical sections.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_tp_btf.c`
TP-BTF entry/exit hooks using cgroup local storage to create/delete/recreate values and verify they persist consistently across paired syscall enter/exit for a target task. Outputs are `enter_cnt`, `exit_cnt`, and `mismatch_cnt`; role is per-cgroup storage lifetime/order validation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/clone_attach_btf_id.c`
Single trivial fentry program `fentry_handler` on `bpf_fentry_test1`. Role is likely attachment cloning/BTF ID coverage; source itself is intentionally minimal.
