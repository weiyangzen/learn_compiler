## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_subflow.c`
Purpose: `sockops` plus `cgroup/getsockopt` coverage for MPTCP subflow metadata. Key symbols are global `cc`/`pid`, hash map `mptcp_sf` keyed by `mptcp_sock->token`, `mptcp_subflow()` marking subflows by creation order, and verification helpers checking `sk_mark` and congestion control on the second subflow. Dependencies/integration: `bpf_tracing_net.h`, `mptcp_bpf.h`, MPTCP CO-RE types and `bpf_setsockopt`; risk is token-scoped state is never deleted here, so the test depends on controlled lifetime and small scale.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcpify.c`
Purpose: force selected `update_socket_protocol` calls to return `IPPROTO_MPTCP` instead of TCP. Important symbols are global `pid` and `BPF_PROG(mptcpify)` filtering by process, family, type, and protocol. Dependency is fmod-ret attach semantics; study note is this is a narrow protocol-rewrite shim, not a full socket policy program.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/nested_acquire.c`
Purpose: validate nested acquire/release kfuncs on different embedded-field offsets. `test_nested_acquire_nonzero` passes `&sk->sk_write_queue`; `test_nested_acquire_zero` passes `&sk->__sk_common`; both release with `bpf_kfunc_nested_release_test()`. Dependency is the test kmod kfunc header; risk is entirely verifier/kfunc-contract oriented, with no runtime assertions beyond successful load/execute.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_common.h`
Purpose: shared ksym declarations for nested trusted-pointer tests. It exposes `bpf_cpumask_test_cpu()` and `bpf_cpumask_first_zero()` against `struct cpumask`. Integration role is to centralize prototype shape so success and failure programs exercise the same APIs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_failure.c`
Purpose: negative verifier cases for nested trusted/untrusted pointer handling. It defines `sk_storage_map`, then intentionally passes `task->user_cpus_ptr` to `bpf_cpumask_test_cpu()` and `skb->next` to `bpf_sk_storage_get()`, with expected `__failure` messages documenting the verifier boundary. Study note: the file is useful as a catalog of rejected nested-field trust patterns.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_success.c`
Purpose: positive counterparts for nested trust rules. `test_read_cpumask`, `test_skb_field`, and `test_nested_offset` prove that `task->cpus_ptr`, `skb->sk`, and `&task->cpus_mask` are accepted; `sk_storage_map` matches the failure file for symmetry. Integration role is verifier acceptance coverage for nested field trust propagation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/net_timestamping.c`
Purpose: test timestamping sockops callbacks, forbidden helper access in those callbacks, and latency accounting across sendmsg/sched/send-sw/ack stages. Important symbols are storage map `sk_stg_map`, hash `time_map`, counters like `nr_snd`/`nr_ack`, `delay_info`, and `bpf_test_delay()` which correlates socket cookie plus `tskey`. Dependencies include `bpf_sock_ops_enable_tx_tstamp` ksym, kernel `skb_shared_info` layout, and sockops callback opcodes; risk is manual pointer arithmetic on `skb->head + skb->end` and global counters make this very test-specific.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/netcnt_prog.c`
Purpose: cgroup skb traffic counter with per-CPU aggregation and simple bandwidth gate. `percpu_netcnt` and `netcnt` store packet/byte counts, and `bpf_nextcnt()` periodically folds percpu values into shared storage then compares byte growth against `MAX_BPS` over elapsed time. Study note: correctness depends on layout from `netcnt_common.h`; risk is rate estimation is coarse and uses relaxed sync primitives suited for selftest, not precise accounting.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/netif_receive_skb.c`
Purpose: broad `bpf_snprintf_btf()` formatting test suite, attached to `tp_btf/netif_receive_skb`. Key pieces are `strdata`, `ret/num_subtests/ran_subtests/skip`, helper `__strncmp`, and the `TEST_BTF` macros that build type-specific expected strings across scalars, enums, structs, arrays, bitfields, and bad-pointer cases. Dependencies are `btf_ptr.h`, `bpf_core_type_id_kernel`, and compiler support for `__builtin_btf_type_id`; risk is high brittleness to formatting changes by design.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/netns_cookie_prog.c`
Purpose: validate `bpf_get_netns_cookie()` across sockops, sk_msg, tcx ingress, and cgroup skb ingress. It stores per-socket cookies in `sockops_netns_cookies`/`sk_msg_netns_cookies`, moves a socket into `sock_map`, and records both `NULL` and packet-context cookie results into globals. Study note: the file checks API availability and context-dependent behavior rather than enforcing namespace policy.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/normal_map_btf.c`
Purpose: exercise intrusive BPF list support inside a normal array map value with BTF-described `__contains` metadata. `array` stores `map_value { head, lock }`; `add_to_list_in_array()` allocates `node_data`, pushes it under the map value lock, and gates execution by `pid`/`done`. Dependencies are `bpf_experimental.h` object allocation/list APIs; risk is the single-entry map and one-shot global flag keep it strictly test-scoped.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_array.c`
Purpose: cover percpu kptr allocation, update, iteration, destruction, and related map types. Key symbols are `array` storing `struct elem { sum; __percpu_kptr *pc; }`, globals `nr_cpus/my_pid/cpu0_field_d/sum_field_c`, the `test_array_map_*` fentry programs, a `percpu` array map updated with a 64-bit literal, and `percpu_cgroup_storage` touched from cgroup skb. Dependencies include `bpf_percpu_obj_new`, `bpf_per_cpu_ptr`, `bpf_this_cpu_ptr`, `bpf_kptr_xchg`, `bpf_for`, and RCU ksms; risk/study note: it mixes success-path semantics and race-handling patterns, especially in `test_array_map_10`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_cgrp_local_storage.c`
Purpose: same percpu-kptr lifecycle theme, but using cgroup local storage instead of array map storage. `cgrp` is a `BPF_MAP_TYPE_CGRP_STORAGE` holding `struct elem`; programs allocate via `bpf_cgrp_storage_get(task->cgroups->dfl_cgrp, ...)`, fill CPU0, then summarize across `nr_cpus`. Integration role is to verify percpu kptrs interact correctly with local-storage ownership.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_fail.c`
Purpose: negative verifier/allocator cases for percpu objects. Each `test_array_map_*` is annotated with expected failure text for illegal store to referenced kptr, type mismatch on `bpf_kptr_xchg`, misuse of `bpf_this_cpu_ptr`, wrong drop helper, unsupported struct contents, special fields, and oversize structs. Study note: this file is valuable as a compact rulebook for percpu object constraints.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/perf_event_stackmap.c`
Purpose: basic perf-event stack capture coverage. It defines `stackmap`, `stackdata_map`, status globals, and `oncpu()` which tests both `bpf_get_stackid()` and `bpf_get_stack()` for kernel and user stacks. Integration role is minimal functional coverage of stack helpers and stack-trace map plumbing.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/perfbuf_bench.c`
Purpose: perf buffer throughput benchmark. `bench_perfbuf()` emits `batch_cnt` copies of `sample_val` to `perfbuf` on `sys_getpgid` fentry and increments aligned `dropped` on output failure. Study note: there is no correctness logic beyond aggregate drop counting; the alignment hints indicate contention/false-sharing awareness.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/preempt_lock.c`
Purpose: verifier coverage for `bpf_preempt_disable()/enable()` balancing and forbidden sleepable operations in non-preemptible regions. It mixes failing entry programs, helper subprograms, global subprogram call chains, and successful balanced cases including `bpf_guard_preempt()`. Dependencies are `bpf_experimental.h`, weak ksym `bpf_copy_from_user_str`, and verifier message matching; risk is the file is about control-flow/resource-state validation, not runtime behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/preempted_bpf_ma_op.c`
Purpose: exercise preempted memory-allocation operations over a large array of kptr-bearing values. `del_then_add_array()` uses `bpf_loop()` to clear then repopulate 512-element slices of `array`; four fentry programs operate on different quarters, with `nomem_err` recording allocation failure. Integration role is concurrency/allocator stress for `bpf_obj_new` plus `bpf_kptr_xchg`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/prepare.c`
Purpose: tiny fixture object with a ringbuf, array map, and a cgroup skb program that just clears global `err`. Integration role appears to be loader/preparation plumbing rather than behavior; visible code has no map use yet. Risk/study note: the interesting part is the object shape, not the program body.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/priv_freplace_prog.c`
Purpose: privileged freplace target implementation. `new_xdp_prog2()` replaces `xdp_prog1` and returns `XDP_DROP`. Integration role is to supply a simple, easily distinguishable replacement program for privilege/replace tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/priv_map.c`
Purpose: define a privileged queue map object `priv_map` with one `__u32` slot. There is no program section, so the file’s role is map-only object loading and permission coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/priv_prog.c`
Purpose: define a privileged XDP program returning `XDP_DROP`. Integration role is the simplest possible executable object for privilege-related loader tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pro_epilogue.c`
Purpose: validate struct_ops-inserted prologue/epilogue code and resulting translated instruction streams. Important pieces are `subprog()`, three naked struct_ops programs with `__xlated` expectations, syscall wrappers asserting numeric results, and `.struct_ops.link` instance `pro_epilogue`. Dependencies are `bpf_testmod`/`bpf_testmod_kfunc` interfaces; study note: this file is about JIT/verifier code generation contracts more than C semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pro_epilogue_goto_start.c`
Purpose: variant of the struct_ops prologue/epilogue test where the main program uses backward gotos to the start. The three naked programs and syscall wrappers verify that inserted prologue/epilogue logic still yields the expected translated layout and return values. Risk is intentionally brittle to instruction placement changes.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pro_epilogue_with_kfunc.c`
Purpose: extend prologue/epilogue testing to include extra kernel-function calls injected around the synthetic code. `test_kfunc_pro_epilogue()` has a single struct_ops entry, with `__xlated` expectations showing conditional kfunc branches before and after the main body, and `syscall_pro_epilogue()` asserts the final arithmetic result. Integration role is codegen coverage when pro/epilogue machinery itself calls kfuncs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler.h`
Purpose: shared ABI/data-layout header for the profiler programs. It defines payload size constants, event enums, variable-length payload carrier structs (`var_exec_data_t`, `var_kill_data_t`, etc.), runtime config struct `profiler_config_struct`, and per-function stats enums/types. Study note: this is the userspace/BPF contract surface, so field ordering and maximum lengths are the high-sensitivity parts.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler.inc.h`
Purpose: main profiler implementation shared by three compile variants. It defines config-backed macros, compatibility shims for kernel struct layout drift, maps (`data_heap`, `events`, kill cache, stats, allowlists), many helpers for cgroup/path/ancestor population, and probes for sysctl writes, kill, exec, file open/link/symlink, and fork that emit perf events. Dependencies are extensive: CO-RE reads, experimental helpers/macros, perf output, map-backed allowlists, and optional cgroup-v1 resolution; risks are buffer-length accounting, kernel-layout compatibility branches, and complex payload packing.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler1.c`
Purpose: build variant of `profiler.inc.h` with `UNROLL` and `INLINE __always_inline`. Integration role is to compile the shared implementation under aggressive inlining/unrolling to cover verifier/codegen differences.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler2.c`
Purpose: second build variant of the profiler with `UNROLL` disabled and `INLINE` empty, plus `barrier_var(var)` as a no-op macro. Study note: it exists to test the same logic under different compiler/verifier shapes rather than different runtime behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler3.c`
Purpose: third build variant with `UNROLL` enabled but `INLINE __noinline`. Integration role is again compilation-shape coverage, specifically stressing subprogram boundaries in the shared profiler code.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf.h`
Purpose: shared Python stack unwinder/perf-event implementation. It defines PID/thread/frame/symbol/event structs, maps for per-pid config, symbol interning, stats, perf output, and stack traces, helper readers like `get_thread_state()`/`get_frame_data()`, optional `bpf_loop` path, and core `__on_event()` that resolves Python frames and emits `Event`. Dependencies include CPython offset config from userspace, raw tracepoint context, user-memory reads, and compile-time feature macros (`USE_BPF_LOOP`, `SUBPROGS`, `GLOBAL_FUNC`, iterator/unroll modes); risks are architecture/runtime offset sensitivity and large loop/unroll pressure.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf100.c`
Purpose: instantiate `pyperf.h` with `STACK_MAX_LEN 100`. Integration role is a medium-depth unwind variant for code-size and runtime coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf180.c`
Purpose: instantiate `pyperf.h` with `STACK_MAX_LEN 180` and conditional `UNROLL_COUNT 90` for old BPF CPU versions or Clang 18. Study note: the file documents a real compiler/code-size hazard and encodes the mitigation in preprocessor logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf50.c`
Purpose: small-depth `pyperf` instantiation with `STACK_MAX_LEN 50`. Integration role is a lighter-weight baseline variant.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf600.c`
Purpose: deep-stack `pyperf` build with `STACK_MAX_LEN 600` and capped `UNROLL_COUNT 150`. Risk/study note: comments make clear this is about keeping BPF jump offsets and total instruction count within architecture/compiler limits.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf600_bpf_loop.c`
Purpose: 600-frame `pyperf` variant using `USE_BPF_LOOP` instead of compile-time unrolling. Integration role is coverage of callback-based frame processing and reduced static code size.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf600_iter.c`
Purpose: 600-frame `pyperf` variant using subprograms plus `bpf_for` iteration (`USE_ITER`, `NO_UNROLL`). Study note: this variant targets modern loop support and different verifier/codegen characteristics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf600_nounroll.c`
Purpose: 600-frame `pyperf` variant with unrolling disabled. Integration role is another code-size/performance tradeoff point for the same unwinder logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf_global.c`
Purpose: `pyperf` build using `GLOBAL_FUNC`, making `__on_event()` global/non-static. Integration role is to test global-subprogram calling conventions and verifier handling.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf_subprogs.c`
Purpose: `pyperf` build using `SUBPROGS`. Integration role is explicit subprogram-based compilation of the shared unwinder logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/raw_tp_null.c`
Purpose: verify `PTR_MAYBE_NULL` handling on module raw tracepoint arguments. `test_raw_tp_null()` filters by `tid` and uses inline asm to increment `i` differently depending on whether `skb` is null, with comments explaining the dead-code-elimination hazard. Study note: the main signal is codegen/verifier preservation of nullability, not packet logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/raw_tp_null_fail.c`
Purpose: negative nullability tests for raw tracepoint args. Two programs intentionally dereference maybe-null trusted pointers from a module tracepoint arg and from `sched_pi_setprio`, with expected verifier messages. Integration role is to pin down `trusted_ptr_or_null_` enforcement.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree.c`
Purpose: positive API coverage for intrusive BPF rbtrees. It defines several roots/locks, comparator `less`, and programs covering add, nested roots, remove, array-of-roots handling, first/remove behavior, and aliasing after runtime-checked remove. Dependencies are `bpf_experimental.h` object, rbtree, and spin-lock APIs; risk is manual lifetime management via `bpf_obj_drop()` and lock discipline.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_btf_fail__add_wrong_type.c`
Purpose: BTF/type mismatch failure case where the tree root declares `__contains(node_data, node)` but insertion uses `node_data2` with a different layout. `less2()` matches the wrong type on purpose. Study note: this is about static BTF/containment checking, not runtime tree behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_btf_fail__wrong_node_type.c`
Purpose: BTF load failure where `__contains` points at a field that is not `struct bpf_rb_node`. The file uses `struct bpf_list_node node` inside `node_data`, then declares an rb_root containing it. Integration role is negative metadata validation for intrusive container declarations.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_fail.c`
Purpose: negative verifier cases for rbtree APIs. It covers missing lock for add/remove/first, missing drop after remove, double-tree insertion, unchecked null remove result, use-after-release-on-unlock, and illegal callback behavior inside comparators. Study note: the expected messages document both ownership rules and forbidden operations inside rbtree callbacks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_search.c`
Purpose: test tree traversal helpers `bpf_rbtree_root/left/right` and multi-tree membership via refcounted nodes. `rbtree_search()` inserts nodes into two differently-keyed roots, walks `groot0` toward `lookup_key`, garbage-collects visited nodes, acquires a reference to the match, then removes it from `groot1`; macro-generated programs validate spin-lock requirements and verifier return types for traversal helpers. Dependencies are `bpf_refcount_acquire`, `can_loop`, and intrusive-tree helpers; risk is deliberate reliance on lock-held non-owning references.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_search_kptr.c`
Purpose: search/traversal coverage where tree nodes themselves hold `__kptr` payloads. `rbtree_search_kptr()` and `_ref()` allocate nodes and payloads, validate payload retrieval via temporary `bpf_kptr_xchg(..., NULL)` while traversing, then fully drain the trees; `non_own_ref_kptr_xchg_no_lock()` is a negative case using a non-owning tree reference without lock protection. Study note: this file combines rbtree ownership rules with kptr lock discipline.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rcu_read_lock.c`
Purpose: extensive verifier/resource-state coverage for `bpf_rcu_read_lock()/unlock()` in sleepable and non-sleepable programs. It includes positive task/cgroup/task-storage access patterns, explicit acquire/release escape via `bpf_task_acquire`, and many imbalance or forbidden-sleepable-helper cases, plus subprogram/global-function propagation tests. Dependencies are task storage, key/task ksyms, `bpf_copy_from_user*`, and CO-RE task traversal; risk is this file is almost entirely about verifier state modeling across control flow and call graph boundaries.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rcu_tasks_trace_gp.c`
Purpose: simple syscall hook invoking `bpf_kfunc_call_test_call_rcu_tasks_trace(&done)`. Integration role is single-kfunc coverage for the RCU tasks-trace grace-period path.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/read_cgroupfs_xattr.c`
Purpose: read a cgroup xattr while iterating ancestor cgroups from an LSM `file_open` hook. Important symbols are `target_pid`, `xattr_value`, expected string constants, booleans `found_value_a/b`, and `bpf_for_each(css, ..., BPF_CGROUP_ITER_ANCESTORS_UP)` combined with `bpf_cgroup_read_xattr()`. Dependencies are experimental cgroup kfuncs and explicit `bpf_rcu_read_lock`; risk is fixed 64-byte buffer and equality checks assume exact returned lengths.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/read_vsyscall.c`
Purpose: compare behavior of multiple user/kernel memory read helpers against a chosen `user_ptr`. It records return codes from `bpf_probe_read*`, `bpf_probe_read_user*`, `bpf_copy_from_user*`, and task-specific variants into `read_ret[10]` for a target pid. Integration role is helper-behavior matrix testing, especially around special mappings like vsyscall.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/recursion.c`
Purpose: test map-operation recursion handling through fentry on `htab_map_delete_elem`. `on_delete()` increments `pass1` for `hash1`, increments `pass2` for `hash2`, and recursively deletes from `hash2` again. Study note: the file is intentionally tiny because the interesting behavior is re-entrant helper execution.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg4_prog.c`
Purpose: cgroup `recvmsg4` address rewrite for IPv4 sockets. It filters family and type, calls `get_set_sk_priority()`, then forces `user_ip4`/`user_port` to fixed server values. Integration role is positive recvmsg address-rewrite coverage for IPv4.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg6_prog.c`
Purpose: IPv6 counterpart to `recvmsg4_prog.c`. It validates family and type, calls `get_set_sk_priority()`, then rewrites `user_ip6[]` and `user_port` to fixed constants. Study note: the address constants cover a full 128-bit rewrite path.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg_unix_prog.c`
Purpose: Unix-domain recvmsg address rewrite using kernel sock-addr context accessors. `recvmsg_unix_prog()` uses `bpf_cast_to_kern_ctx`, `bpf_sock_addr_set_sun_path()`, checks `uaddrlen`, casts `uaddr` back to `sockaddr_un`, and `memcmp`s the resulting path. Dependencies are `bpf_kfuncs.h` kernel-context helpers; risk is strict dependence on correct kernel-context layout/cast support.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/refcounted_kptr.c`
Purpose: comprehensive positive coverage for refcounted objects used across rbtree, list, and map kptr storage. It defines multiple roots/locks plus `stashed_nodes`, then macro-generates many read/remove scenarios, tests list edge APIs, wrong-owner setups, sleepable rbtree usage, and a percpu-hash refcount observation helper using `probe_read_refcount()`. Dependencies are intrusive collection APIs, `bpf_refcount_acquire`, `bpf_kptr_xchg`, optional explicit RCU locking, and careful `bpf_obj_drop`; risk/study note: ownership transitions are subtle and this file is the densest reference for them.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/refcounted_kptr_fail.c`
Purpose: negative cases for refcounted-node ownership leaks and invalid locking across RCU regions. It covers leaked `bpf_refcount_acquire()` results, maybe-null acquire input, owning-ref escape after tree insertion, and a sleepable program that holds a spin lock across distinct RCU critical sections. Integration role is verifier enforcement for refcount/lock state.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/res_spin_lock.c`
Purpose: positive runtime coverage for resource spin locks (`bpf_res_spin_lock`). It tests AA detection on the same underlying map element, AB/BA ordering across global locks, and exhaustion of the held-lock tracking table with timeout fallback in `res_spin_lock_test_held_lock_max()`. Dependencies are `struct bpf_res_spin_lock`, IRQ/time helpers, and assumptions about `struct rqspinlock_held`; risk is timing-based behavior in the held-lock-max test.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/res_spin_lock_fail.c`
Purpose: negative verifier/runtime-contract cases for resource spin locks. It checks bad argument provenance/offset, AA deadlock, mismatched unlock variants, out-of-order unlock, variable offsets, nonexistent lock metadata in maps/kptrs, and includes a couple of successful “out of order acquire but ordered release” cases. Study note: this file documents the API’s structural requirements very explicitly via expected messages.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/ringbuf_bench.c`
Purpose: ring buffer producer benchmark supporting reserve/submit and output modes. Key symbols are `ringbuf`, tuning globals `batch_cnt/use_output/bench_producer/wakeup_data_size`, counters `dropped`/`hits`, and `get_flags()` which chooses wakeup behavior using `bpf_ringbuf_query()`. Integration role is throughput and wakeup-policy benchmarking rather than semantic validation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/security_bpf_map.c`
Purpose: hook `security_bpf_map` with fmod-ret to selectively deny writable access to one protected map. `prot_status_map` gates enforcement, `prot_map` is protected, `not_prot_map` is not, and `fentry_dummy1()` keeps both maps referenced. Study note: the logic is intentionally narrow and models permission decisions by map identity plus `FMODE_WRITE`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg4_prog.c`
Purpose: IPv4 cgroup `sendmsg4` rewrite/deny coverage. `sendmsg_v4_prog()` rewrites source and destination only for expected UDP cases and rejects unexpected inputs; `sendmsg_v4_deny_prog()` always returns 0. Dependencies include `bpf_sockopt_helpers.h` for priority handling and endian helpers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg6_prog.c`
Purpose: IPv6 sendmsg rewrite matrix. It includes a main UDP rewrite path, a v4-mapped destination rewrite, a wildcard destination rewrite, a preserve-destination pass-through program, and an unconditional deny program. Study note: this file covers several address-family corner cases in cgroup sendmsg hooks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg_unix_prog.c`
Purpose: Unix-domain sendmsg rewrite and deny coverage. `sendmsg_unix_prog()` rewrites `sun_path` through `bpf_sock_addr_set_sun_path()` and validates resulting buffer/length; `sendmsg_unix_deny_prog()` rejects. Dependencies mirror the recvmsg Unix file, but on send path.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/set_global_vars.c`
Purpose: exercise loader-side global variable relocation and access over many scalar, enum, array, nested-struct, union, and multi-dimensional forms. `test_set_globals()` reads from every declared global into volatile `a`, including nested anonymous structs/unions and enum-indexed arrays. Study note: there is almost no runtime logic; the important surface is symbol/type diversity.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/setget_sockopt.c`
Purpose: broad sockopt get/set selftest across LSM socket creation, sockops callbacks, and cgroup getsockopt override. It defines per-level test tables (`sol_socket_tests`, `sol_tcp_tests`, `sol_ip_tests`, `sol_ipv6_tests`), helper loops using `bpf_loop()`, bind-to-device checks, TCP special cases (`TCP_CONGESTION`, `TCP_MAXSEG`, saved SYN), counters for callback occurrences, and a cgroup getsockopt program exposing `tp->bpf_sock_ops_cb_flags`. Dependencies are CO-RE casts into `struct sock`/`struct tcp_sock`, many sockopt constants, and `CONFIG_HZ`; risk is wide kernel-version sensitivity by design.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sk_bypass_prot_mem.c`
Purpose: test socket option `SK_BPF_BYPASS_PROT_MEM` and observe protocol memory accounting on socket initialization. It declares per-protocol ksyms for per-cpu forward allocation, sums them in `get_memory_allocated()`, captures allocations in `fentry_tcp_init_sock`/`fentry_udp_init_sock`, and verifies set/get sockopt in `cgroup/sock_create`, returning errors via `bpf_set_retval()`. Study note: the accounting path relies on specific `sk_prot` internals.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sk_storage_omem_uncharge.c`
Purpose: verify socket local-storage cleanup and `sk_omem_alloc` state during destruction. `inet6_sock_destruct` locates a tracked socket by cookie and sentinel storage value `0xdeadbeef`, saving `sk_ptr`; `fexit/bpf_sk_storage_free` then confirms the same socket and records `omem`. Integration role is destructor-path observation for storage memory uncharge.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/skb_load_bytes.c`
Purpose: minimal coverage of `bpf_skb_load_bytes()`. `skb_process()` reads 10 bytes from global `load_offset` into a stack buffer and stores the helper return code in `test_result`. Study note: no packet parsing is done; it is purely a helper result probe.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/skb_pkt_end.c`
Purpose: packet-end bounds checking and checksum-recompute coverage. `get_iphdr()` enforces a combined Ethernet/IPv4/TCP minimum length, `main_prog()` validates TCP, reads `urg_ptr`, mutates the IP protocol byte through `bpf_skb_store_bytes(..., BPF_F_RECOMPUTE_CSUM)`, and returns the urgent pointer. Risk is this is a classic verifier-bounds test where pointer ordering matters.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_addr_kern.c`
Purpose: thin syscall wrappers around test kfuncs operating on kernel sockets. Functions initialize, close, connect, bind, listen, sendmsg, and query socket names through `bpf_kfunc_*` helpers. Integration role is exposing kernel-socket operations to the selftest harness.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_destroy_prog.c`
Purpose: destroy selected TCP/UDP IPv6 sockets through iterator programs using `bpf_sock_destroy`. `sock_connect()` stores cookies of connected client sockets; `iter_tcp6_client/server` and `iter_udp6_client/server` match either stored cookies or `serv_port` and destroy those sockets. Dependencies include iterator contexts and `bpf_tracing_net.h`; risk is action is destructive by design and tightly tied to test setup.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_destroy_prog_fail.c`
Purpose: negative load test showing `bpf_sock_destroy` is not allowed from `tp_btf/tcp_destroy_sock`. The body simply calls the kfunc and expects verifier rejection. Integration role is permission-scope documentation for the kfunc.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_iter_batch.c`
Purpose: iterator-based socket batch inspection and targeted destruction for reuseport-style scenarios. `iter_tcp_soreuse()` and `iter_udp_soreuse()` filter family/state/loopback/port, compute listener or UDP bucket values using kernel hashing fields, and stream out index plus socket cookie; `iter_tcp_destroy()` destroys a socket matching `destroy_cookie`. Dependencies are CO-RE into network internals, `test_jhash.h`, and seq-write output; risk is direct reliance on kernel hash implementation details.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_ops_get_sk.c`
Purpose: regression test for `SOCK_OPS_GET_SK()`/`SOCK_OPS_GET_FIELD()` context-conversion when destination and source registers alias. The three naked sockops programs encode same-register and different-register cases and set global bug/null flags depending on whether `is_fullsock==0` correctly zeroes the loaded register. Study note: the file is really about JIT/verifier-emitted access sequences, not socket logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/socket_cookie_prog.c`
Purpose: verify socket cookie stability across multiple hook types during connect. `set_cookie()` creates socket storage with `cookie_key` and low nibble marker, `update_cookie_sockops()` ORs in `local_port << 8` if the cookie matches, and `update_cookie_tracing()` ORs in `0xF0` from an fexit hook. Integration role is cross-context cookie-consistency coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockmap_parse_prog.c`
Purpose: minimal `sk_skb` parser/verdict-path data access test. `bpf_prog1()` ensures at least 10 bytes via `bpf_skb_pull_data()`, writes `d[7] = 1`, and returns `skb->len`. Study note: the “pointless” write is intentional verifier and strparser coverage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockmap_tcp_msg_prog.c`
Purpose: trivial `sk_msg` program returning `SK_PASS`. Integration role is a baseline message-path program for sockmap tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockmap_verdict_prog.c`
Purpose: `sk_skb2` redirect verdict program selecting RX or TX sockmap based on packet bytes. It reads two control bytes, rewrites the first 8 bytes to a marker pattern, sinks local/remote ports for access coverage, and calls `bpf_sk_redirect_map()` into `sock_map_rx` or `sock_map_tx`. Study note: `sock_map_msg` and `sock_map_break` are defined for the broader test object even though unused in this function.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_inherit.c`
Purpose: custom sockopt inheritance test using cloned and non-cloned socket storage. Three storage maps distinguish cloned listener->child inheritance (`cloned1_map`, `cloned2_map`) from listener-only state; `get_storage()`, `_getsockopt()`, and `_setsockopt()` read/write one-byte values keyed by custom optnames. Study note: the `page_size` trimming logic also exercises large-user-buffer handling.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_multi.c`
Purpose: cgroup sockopt chain-composition test. `_getsockopt_child()` expects kernel/previous stage value `0x80` and rewrites to `0x90`, `_getsockopt_parent()` expects `0x90` and rewrites to `0xA0`, and `_setsockopt()` increments `IP_TOS` by `0x10`. Integration role is explicitly multi-program sequencing.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_qos_to_cc.c`
Purpose: map IPv6 traffic class to TCP congestion-control change. On `SOL_IPV6/IPV6_TCLASS`, it reads current `TCP_CONGESTION`, requires `cubic`, and switches to `reno` if the class is `0x2d`. Dependencies are mixed getsockopt/setsockopt on `ctx->sk`; risk is fixed string comparisons and reliance on CC names.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_sk.c`
Purpose: broad cgroup sockopt interception with storage-backed custom options and selective bypass/override of kernel handling. It exercises netns cookie helpers, AF_NETLINK bypass, raw-socket TCP saved-SYN access, custom handling for `IP_FREEBIND`, `SO_SNDBUF`, `TCP_CONGESTION`, `TCP_ZEROCOPY_RECEIVE`, and a custom level stored in `socket_storage_map`. Study note: the file is both policy logic and helper-availability coverage; the `page_size` behavior is important for large user buffers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg.c`
Purpose: positive coverage for the BPF stack-argument calling convention on supported arches/features. It tests many-arg scalar calls, pointer stack args, mixed scalar/pointer stack args, nested bpf-to-bpf forwarding, dynptr stack args, shared outgoing-arg areas for multiple callees, and async timer callback invocation, with a fallback stub path when unsupported. Dependencies are architecture macros, `__BPF_FEATURE_STACK_ARGUMENT`, timer helpers, and `bpf_dynptr`; study note: the supported and fallback halves are both part of the contract.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_fail.c`
Purpose: negative stack-argument and `r11` usage tests. On supported feature builds it checks rejection of a large struct-by-value kfunc stack arg and multiple illegal `r11` ALU/load/store patterns via naked assembly; otherwise it exposes a dummy success program. Integration role is verifier boundary coverage for the new calling convention.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_kfunc.c`
Purpose: positive kfunc-facing stack-argument coverage. It passes scalars, struct pointers, mixed args, dynptrs, raw memory buffers, iterator objects, const strings, and timers to test kfuncs from `bpf_testmod_kfunc.h`, with feature-gated stubs when unsupported. Dependencies include a custom iterator ksym pair and an array map storing `bpf_timer`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_precision.c`
Purpose: verifier precision-backtracking regression for stack args crossing a bpf-to-bpf call into a kfunc. The naked subprog loads incoming arg6 from `r11`, repackages a stack buffer plus size as outgoing args to `bpf_kfunc_call_stack_arg_mem`, and the top-level program uses a random branch to force precision tracking; many `__msg` lines pin expected verifier logs. Study note: this file is purely about verifier precision propagation, not runtime results.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_ips.c`
Purpose: stack-id capture across attachment types. `kprobe_test`, `kprobe_multi_test`, `rawtp_test`, `fentry_test`, and `fexit_test` all write `stack_key` from `bpf_get_stackid()` with different skip counts, and `unused()` forces `CONFIG_UNWINDER_ORC` into BTF. Integration role is stack unwinder/skip-depth coverage across program types.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_map.c`
Purpose: capture stack ids and raw stack data on `sched_switch`. `oncpu()` optionally skips via `control_map`, stores the returned stack id into `stackid_hmap`, and copies stack bytes into `stack_amap` via `bpf_get_stack()`. Study note: it cross-checks stack-trace map and array map behavior using the same key.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_map_skip.c`
Purpose: specifically test skip counts equal to full buffer depth. `oncpu()` runs only for a chosen pid and when `control==0`, asks for stack ids and stack data with `TEST_STACK_DEPTH` skip, and sets `failed` based on old-kernel unsupported behavior or incorrect zero-filled output. Integration role is regression coverage for edge-case skip semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stream.c`
Purpose: exercise the streaming/debug-output subsystem plus arena-fault reporting and deadlock reporting. It covers stdout exhaustion with `bpf_stream_printk`, may-goto timeout, resource-spinlock deadlock diagnostics, direct syscall output, several arena read/write faults including subprog and timer-callback cases, stack printing, invalid stream IDs, and printing while holding a regular spin lock. Dependencies are `bpf_experimental.h`, arena map support, timer callbacks, resource locks, and expected stderr/stdout matchers; risk is strongly architecture- and diagnostics-format-dependent.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stream_fail.c`
Purpose: negative argument-validation tests for `bpf_stream_vprintk`. It checks null vararg pointer rejection, scalar pointer rejection, and non-const format-string rejection through expected verifier messages. Integration role is API contract coverage for stream printing.
