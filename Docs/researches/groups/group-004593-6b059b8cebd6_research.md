## `sources/bpf-next/tools/testing/selftests/bpf/progs/irq.c`
Purpose: verifier selftests for IRQ-disable kfuncs, IRQ-aware spin-lock kfuncs, and sleepability constraints. Key items are `bpf_local_irq_save/restore`, `bpf_copy_from_user_str`, resource locks `lockA/lockB`, and many `__success`/`__failure` programs covering stack-only flag storage, balanced LIFO restore, subprog propagation, flag corruption, ref-array ordering, sleepable helper/global-call rejection inside IRQ-disabled regions, and kfunc-class mismatches. Study note: the file documents the verifier model for “IRQ flag on stack” state as a first-class resource.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iter_buf_null_fail.c`
Purpose: checks verifier handling of nullable iterator buffer pointers. `ctx->key` is treated as `PTR_TO_BUF | PTR_MAYBE_NULL | MEM_RDONLY`; direct dereference must fail, while a local copy guarded by `if (!key) return 0;` succeeds. Risk focus is unsound null-elision on iterator-provided buffers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters.c`
Purpose: broad open-coded numeric iterator testbed plus verifier-state regression coverage. Important symbols include `bpf_iter_num_new/next/destroy`, `bpf_for`, `bpf_repeat`, `MY_PID_GUARD`, maps `amap`/`hash_map`, stack arrays, global iterator `global_it`, and many `__naked` asm programs targeting convergence, precision/read marks, checkpoint eviction, stack-slot typing, and delayed state marking bugs. Integration role: this is the main “iterator semantics and verifier convergence” corpus; study it by separating normal iterator usage patterns from the state-pruning regressions near the end.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_css.c`
Purpose: positive tests for `bpf_for_each(css, ...)` cgroup subtree/ancestor iteration. It acquires root/leaf cgroups from IDs, uses explicit RCU lock/unlock, and counts pre-order descendants, post-order descendants, direct children, and ancestor depth. Risks are cgroup lifetime handling and the requirement that CSS iteration happens under RCU.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_css_task.c`
Purpose: tests `css_task` iteration across LSM, `iter/cgroup`, and sleepable tracing contexts. Key pieces are `bpf_cgroup_from_id/release`, `CSS_TASK_ITER_PROCS`, `iter_css_task_for_each` counting target tasks in a cgroup, `cgroup_id_printer` emitting seq output with prologue/epilogue, and `iter_css_task_for_each_sleep` as a sleepable smoke test. Integration role: shows both seq-iterator style and hook-triggered counting on the same iterator primitive.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_looping.c`
Purpose: smaller asm-heavy tests for numeric iterator loops. It includes a BTF-emission workaround (`force_clang_to_emit_btf_for_externs`), then covers first-element consumption, missing NULL checks, wrong-sized reads, simple accumulation loops, and a widening-stack-size regression via a subprog whose stack depth changes by branch. Study note: this file is narrower than `iters.c`; it is mostly about low-level verifier behavior for iterator loops emitted from inline asm.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_num.c`
Purpose: functional correctness checks for numeric iterators and `bpf_for`. It stores results into globals next to expected constants for empty ranges, negative/positive ranges, extreme `INT_MIN/INT_MAX` endpoints, invalid range errors, `BPF_MAX_LOOPS` bounds, and element-count behavior when overfetching or initializing invalid iterators. Integration role: user space can compare `res_*` against `exp_*` without parsing logs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_state_safety.c`
Purpose: verifies iterator stack-object lifetime rules and tamper resistance. It tests create/destroy, leaking refs, destroy/next before init, direct and helper-based overwrites of iterator storage, double create/destroy, post-destroy use, reading opaque iterator slots, and a branch-pruning bug where generic spills must not be conflated with iterator state. Study note: the core invariant is that iterator stack memory is opaque, stateful, and not reusable as arbitrary data until properly destroyed.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task.c`
Purpose: positive task-iterator coverage under RCU. It counts all processes, all threads matching `target_pid`’s TGID, and the current process’s thread set; it also executes clearly invalid `bpf_for_each(task, pos, NULL, ...)` forms where the loop body should never run, using `invalid_cnt` as a guard. Risk focus is correct flag usage and holding RCU across iteration.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task_failure.c`
Purpose: negative tests for task/CSS iterator preconditions. It asserts failures for iterating without RCU, unlocking and relocking inside the loop body, using CSS iteration without RCU, and calling `css_task` from an unsupported program type. Integration role: this file is the contract boundary for iterator context requirements.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task_vma.c`
Purpose: records VMAs of a target task using `bpf_for_each(task_vma, ...)`. It snapshots up to 1000 `(vm_start, vm_end)` pairs into `vm_ranges` and publishes the count in `vmas_seen`, guarded so collection runs once for the matching PID. Study note: this is a simple positive example of task-scoped iterator use with bounded result storage.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_testmod.c`
Purpose: tests trust/RCU classification of pointers returned by iterator kfuncs against test-module kfunc expectations. It distinguishes trusted VMA pointers, RCU task pointers, non-trusted numeric iterator element pointers, and direct RCU-returning kfuncs that require RCU critical sections. Risk focus is pointer-class correctness: `trusted`, `rcu`, `rdonly_mem`, and `possibly NULL` are all kept distinct.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_testmod_seq.c`
Purpose: tests a custom ksym-backed iterator type `bpf_iter_testmod_seq`. Important symbols are the opaque iterator struct, `*_new/next/value/destroy` ksyms, `bpf_for_each(testmod_seq, ...)`, and expected-state log checks for active/drained iterator states. Risks: calling the getter before initialization or after destroy is invalid; this file also shows that “getter on live iterator” is part of the supported ABI.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/jeq_infer_not_null_fail.c`
Purpose: regression for unsound NULL inference across `!=` comparison of unrelated pointer classes. It compares a `map_value_or_null` lookup result to a `PTR_TO_BTF_ID` field (`inner_map_meta`) in inline asm and then dereferences the map value register directly. Study note: equality/inequality against another pointer must not promote `map_value_or_null` to non-NULL unless the verifier can prove aliasing semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/jit_probe_mem.c`
Purpose: exercises JITed memory access on a kptr acquired from a test kfunc and stored in a global map-like slot `v`. It reads fields from `struct prog_test_ref_kfunc` via inline asm and accumulates them into `total_sum`, with `bpf_kptr_xchg` used to install/release ownership. Risk focus is direct access through `PTR_UNTRUSTED`-style memory and correct release on failure paths.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfree_skb.c`
Purpose: packet/free-path tracing plus fentry/fexit verification on `eth_type_trans`. It defines local mirror structs for `sk_buff`, `net_device`, related callbacks, extracts metadata using `__builtin_preserve_access_index`, probes packet bytes, emits debug prints, optionally outputs packet data through a perf-event array, and checks that fentry/fexit see different packet lengths around L2 header consumption. Risks: the local struct layouts must match kernel ABIs closely enough for CO-RE-style access.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_destructive.c`
Purpose: trivial call-through to a destructive test kfunc. Integration role is mostly loader/verifier coverage for destructive kfunc invocation from a TC program. Study note: all semantics live in the external test module, not in this file.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_fail.c`
Purpose: negative kfunc argument and lifetime tests. It covers bad syscall buffer sizes, nullable syscall args, writing into read-only returned memory, use-after-release on returned buffers, OOB reads, non-const size rejection, acquiring non-struct memory as a referenced object, and pointer-type mismatch for context arguments. Risk theme is “kfunc-provided memory has strict size, mutability, and ownership rules.”

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_race.c`
Purpose: minimal TC program calling a test-module kfunc to exercise race/unload paths around kfunc resolution. There is no local logic beyond the call site. Study note: this is a harness file, not a behavioral implementation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_test.c`
Purpose: the main positive suite for kfunc call ABI semantics. It tests integer width/sign behavior (`test1/2/4/5` and asm variant), acquiring/releasing refcounted objects, passing stack memory with size contracts, syscall entry variants, reading/writing helper-returned memory, a static-unused-arg case, and ownership transfer of `bpf_testmod_ctx` into a map `__kptr`. Integration role: this file is the positive counterpart to `kfunc_call_fail.c`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_test_subprog.c`
Purpose: checks that kfuncs and ksyms behave correctly across subprogram calls. `f1` resolves `skb->sk`, reads per-CPU `bpf_prog_active`, stores `active_res`, reads socket state through a kfunc-returned `sock *`, and returns the lower bits of another kfunc result. Study note: useful for verifying subprog verification/linkage and per-CPU ksym access together.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_implicit_args.c`
Purpose: tests implicit `bpf_prog_aux` argument handling for kfuncs. It demonstrates successful calls to normal and legacy forms, explicit failure for illegally exported `_impl` symbol resolution, and a legacy `_impl` symbol that remains callable. Risk focus is symbol exposure and loader-side resolution, not runtime branching.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_module_order.c`
Purpose: verifies that module kfunc lookup works regardless of call order. `call_kfunc_xy` and `call_kfunc_yx` just expect the two ksyms to return matching `'x'`/`'y'` bytes. Integration role: this is a compact linker/registration-order smoke test.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kmem_cache_iter.c`
Purpose: positive iterator coverage for `iter/kmem_cache` and `bpf_for_each(kmem_cache, ...)`. It seq-prints cache name/size, stores snapshots in `slab_result`, caches a `task_struct` slab entry in `slab_hash`, then later validates `bpf_get_kmem_cache(bpf_get_current_task())` and compares open-coded iteration ordering with the seq iterator output. Risks: fixed result-array sizing and dependence on stable slab names like `"task_struct"`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi.c`
Purpose: positive tests for `kprobe.multi` and `kretprobe.multi`, both wildcard and manual attach modes, with optional attach-cookie validation. It tracks hits for eight core test functions and three test-module functions via `bpf_get_func_ip()` and `bpf_get_attach_cookie()`, using an `fentry` trigger program to make those functions execute. Study note: this is the baseline feature file for multi-kprobe attachment behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_empty.c`
Purpose: placeholder program with `SEC("kprobe.multi/")` to exercise empty-pattern handling. The function body is irrelevant. Integration role is parser/attach validation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_override.c`
Purpose: tests `bpf_override_return()` from both multi-kprobe and classic kprobe contexts. Each program gates on `pid` and then overrides the probed function’s return to `123`. Risk focus is attach-type support for override semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_session.c`
Purpose: tests `kprobe.session` behavior, especially entry-program return controlling whether the paired return probe runs. `session_check()` counts hits by function IP and deliberately returns `1` for test functions 5–8 so their return probes are skipped; it also includes an exact-symbol session attachment to exercise the fast symbol path. Study note: session probes behave differently from ordinary kprobes because entry return is part of control flow.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_session_cookie.c`
Purpose: verifies per-session cookie storage via `bpf_session_cookie()` and `bpf_session_is_return()`. Three session programs on the same function write different cookie values on entry and validate them on return, storing results in separate globals. Risk focus is cookie isolation between multiple programs attached to one session target.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_sleepable.c`
Purpose: sleepability smoke test for `kprobe.multi`. The main program calls `bpf_copy_from_user()` using global `user_ptr`; a separate `fentry` target exists to trigger the path. Study note: the verifier classification of this attach type is the thing being exercised, not the copied data.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_verifier.c`
Purpose: verifier range tests for `kprobe.session` return values. Returning `0` or `1` is accepted; returning `2` is rejected with the expected scalar-range diagnostic. Integration role: documents the binary contract for session kprobe programs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_write_ctx.c`
Purpose: x86-specific context-mutability tests. It writes `ctx->ax` in `kprobe` and `kprobe.multi`, provides a dummy kprobe, and a `?freplace` program writing `regs->di`; a no-op fentry target is included for attach plumbing. Risk focus is architecture-specific pt_regs writeability.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kptr_xchg_inline.c`
Purpose: tests `bpf_kptr_xchg` and `bpf_obj_drop` when referenced only from inline asm. The hidden BSS `__kptr` `ptr` is exchanged with `NULL`, dropped if non-NULL, and `__btf_root()` exists solely to force BTF FUNC records for kfuncs otherwise only seen in asm. Study note: this file is mostly about toolchain/linker metadata generation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/ksym_race.c`
Purpose: minimal race/unload test for percpu `__ksym` access. It dereferences `bpf_testmod_ksym_percpu` through `bpf_this_cpu_ptr()` and returns the integer. Risk focus is external symbol lifetime rather than internal logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_funcs1.c`
Purpose: first half of static-linker function-resolution tests across multiple object files. It defines local/global/weak functions (`subprog`, `set_output_val1`, `set_output_ctx1`, winning `set_output_weak`), uses weak shared globals `my_tid` and `syscall_id`, calls externs from file 2, and emits a BTF FUNC record through `kfunc_gen1()`. Study note: comments explain the “hidden visibility contamination” trick for context-dependent globals.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_funcs2.c`
Purpose: second half of the linked-function tests. It defines `set_output_val2`, `set_output_ctx2`, a losing weak `set_output_weak`, calls back into file 1 from `handler2`, and emits `kfunc_gen2()`. Integration role: together with `linked_funcs1.c`, this validates cross-object calls, weak symbol winner selection, and CO-RE relocations inside weak functions.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list.c`
Purpose: positive coverage for intrusive BPF linked lists, object allocation, and nested list ownership. Helpers `list_push_pop`, `list_push_pop_multiple`, and `list_in_list` exercise front/back push-pop semantics, nested lists inside objects, release-on-unlock behavior, map/global/map-in-map heads, and array-head special cases. Risks: all operations require the correct lock and strict `bpf_obj_drop()` cleanup; this file is a good study source for the intended ownership model.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list.h`
Purpose: shared ABI/configuration for linked-list tests. It defines `bar`, `foo`, `map_value`, array maps, an array-of-maps preinitialized with `inner_map`, and hidden global spin locks/list heads via `private()`. Key study note: `__contains(type, member)` annotations are central because the verifier uses them to type-check list heads against node members.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list_fail.c`
Purpose: exhaustive negative suite for linked-list verifier rules. Macro-generated programs cover missing locks, wrong locks across object/global/map/inner-map heads, unsupported prog types, bad object creation/release calls, use-after-drop/unlock, double insertion, wrong node/head/value types or offsets, and invalid pop-result handling. Integration role: this is the failure-spec for the APIs exercised positively in `linked_list.c`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list_peek.c`
Purpose: tests non-owning `bpf_list_front()`/`bpf_list_back()` peeks. `list_peek()` validates empty and populated behavior under lock and checks first/last keys after pushing 16 nodes; generated negative tests assert either that peeking without holding the head’s lock is invalid or that the returned pointer is a non-owning reference unsuitable for helper/kfunc use. Study note: peek differs from pop because it does not transfer ownership.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_maps1.c`
Purpose: first half of static-linker map merging tests. It defines `map1`, imports `map2`, defines a weak `map_weak`, writes key `1` on sys_enter, and reads key `2` on sys_exit to confirm cross-file shared map objects. Risk focus is link-time compatibility of map declarations rather than per-program logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_maps2.c`
Purpose: second half of the same map-linking tests. It defines `map2`, imports `map1` using typedef aliases for key/value types, defines the losing weak `map_weak`, writes key `2`, and reads key `1`. Study note: the comments document that typedefs/modifiers are ignored for structural map-type comparison.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_vars1.c`
Purpose: first half of linked-variable relocation tests. It uses `__kconfig` externs, a weak `__ksym`, BSS/data/rodata globals including weak winners, externs from file 2, and computes outputs through both direct access and `get_bss_res()` to ensure relocations also work in `.text`. Risk focus is strong/weak resolution across special sections.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_vars2.c`
Purpose: second half of the variable-linking tests. It supplies the strong `CONFIG_BPF_SYSCALL` extern, `__start_BTF` ksym, losing weak data/rodata definitions, and uses `get_data_res()` from `.text`. Integration role: together with file 1, this validates merged symbol strength and cross-object relocation in BSS/data/rodata.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/livepatch_trampoline.c`
Purpose: minimal fentry/fexit smoke test against `cmdline_proc_show`, gated by `my_pid`. It sets `fentry_hit` and `fexit_hit` when the traced task executes the function. Study note: this is specifically aimed at livepatch trampoline interaction with tracing programs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/load_bytes_relative.c`
Purpose: helper behavior test for `bpf_skb_load_bytes_relative()` in `cgroup_skb/egress`. It expects MAC-header access to fault, NET-header access to succeed, and an oversized NET offset to fault, storing pass/fail into `test_result`. Risk focus is hook-specific header origin semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_kptr_stash.c`
Purpose: positive tests for stashing local objects and refcounted objects inside map `__kptr`s and inside other local objects. Important symbols are `node_data` with nested `stashed_in_local_kptr`, `local_with_root` carrying a `bpf_rb_root`, maps `some_nodes` and `refcounted_node_stash`, helper `create_and_stash()`, and refcount flows via `bpf_refcount_acquire`. Study note: this file combines local kptrs, nested ownership, and rbtree membership in one place.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_kptr_stash_fail.c`
Purpose: negative local-kptr tests. One program tries to exchange a `node_data2 *` into a `node_data __kptr`, the other calls `bpf_obj_drop()` on `&res->node` instead of the object base. Risk theme is exact pointee-type matching and zero-offset release requirements.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage.c`
Purpose: positive local-storage coverage for inode, socket, and task storage maps in LSM hooks. `exec` seeds task/inode storage with the current executable inode and dummy value; `unlink_hook`, `inode_rename`, `socket_bind`, and `socket_post_create` verify get/create/delete flows, multi-map associations, and use task storage to block self-unlink. Integration role: this is the main reference for local storage helpers in real hooks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage_bench.c`
Purpose: benchmark harness comparing task-local-storage lookups to hash-map lookups via arrays of inner maps. Configuration comes from volatile globals (`use_hashmap`, `hashmap_num_keys`, `num_maps`, `interleave`); `get_local()` runs `bpf_loop(10000, ...)` and aggregates `hits` and `important_hits`. Study note: the measured operation is intentionally tiny; external setup determines whether the path is task storage or hash lookup.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage_rcu_tasks_trace_bench.c`
Purpose: benchmarks repeated task-storage create/delete while also timing RCU tasks-trace grace periods. `get_local()` touches and deletes task storage, while fentry programs on `rcu_tasks_trace_pregp_step` and `rcu_tasks_trace_postgp` track `gp_times`, `gp_hits`, and unexpected ordering. Risk focus is sequencing between those tracepoints and the workload.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop1.c`
Purpose: classic nested bounded-loop verifier stress. It runs a triangular double loop, reading `PT_REGS_RC(ctx)` on odd outer iterations, and accumulates `sum += i * m`. Study note: the control flow is simple; the value is in the nested-loop shape.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop2.c`
Purpose: tests a `while (true)` loop with data-dependent increments and a bound established by `if (i > 40) break;`. Integration role: small raw-tracepoint bounded-loop example. Risk focus is verifier recognition of termination.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop3.c`
Purpose: extreme do-while loop using a volatile 64-bit counter up to `0x100000000ULL`. It accumulates `PT_REGS_RC(ctx)` every iteration. Study note: this is not about useful runtime behavior; it is about verifier handling of very large loop bounds and volatile state.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop4.c`
Purpose: socket-program bounded loop with `__pragma_loop_no_unroll`. It iterates 20 times and ORs bit positions into `ret` if `skb->len` is nonzero. Integration role: compact example of explicitly non-unrolled bounded loops.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop5.c`
Purpose: `while (1)` socket loop with several distinct break conditions separated by `barrier()` calls. Risk focus is proving boundedness across multiple exits and compiler barriers. Study note: useful if you want a simple “loop with several verifier-visible checkpoints” example.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop6.c`
Purpose: bounded traversal of scatter-gather lists in a `virtqueue_add_sgs` kprobe. It defines helpers to read chained `scatterlist` entries, sums lengths separately for outbound and inbound SG sets, and stores `result = length2 - length1`, guarded by `run_once`. The `WORKAROUND` comment is important: verifier complexity forces `SG_MAX` down from the realistic large value.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lpm_trie.h`
Purpose: shared benchmark ABI for LPM trie tests. It defines `struct trie_key`, the benchmark operation enum, and the special return codes `LPM_BENCH_SUCCESS` and `LPM_BENCH_REINIT_MAP`. Integration role: user space and BPF code share these constants.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lpm_trie_bench.c`
Purpose: LPM trie operation benchmark plus map-free latency tracing. It declares `trie_map`, runtime config globals (`nr_entries`, `prefixlen`, `random`, `op`), per-op callbacks for noop/baseline/lookup/insert/update/delete, and fentry/fexit programs around `bpf_map_free_deferred` that specifically time a map named `"trie_free_map"`. Risk focus is op-specific reinitialization signaling via `LPM_BENCH_REINIT_MAP`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lpm_trie_map.c`
Purpose: map-only companion defining `trie_free_map` for the free-latency benchmark. There are no programs here. Integration role is purely to supply a known-name LPM trie map that the tracing program filters on.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lru_bug.c`
Purpose: regression test around stale map-value pointers and `__kptr_untrusted` fields in an LRU hash. One hook deletes the only map entry and then writes a task pointer through the stale value pointer before triggering another hook that updates the same key; `result` reports whether the stale write incorrectly survived. Study note: this is specifically about post-delete memory reuse safety.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm.c`
Purpose: broad LSM helper/map smoke test. It defines many map types, rejects stack-page `mprotect` for `monitored_pid`, uses a sleepable `bprm_committed_creds` hook to exercise `bpf_copy_from_user()` plus lookups on array/hash/LRU/per-CPU/maps-in-maps, includes a minimal `lsm/task_free`, and tests `bpf_copy_from_user()` syscall semantics in an fentry program. Integration role: this is the general “LSM programs can use these helpers/maps” reference file.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_bdev.c`
Purpose: BPF LSM tracker for block-device integrity events associated with dm-verity. `verity_devices` stores flags per `bd_dev`; sleepable `bdev_setintegrity` records roothash/sign-valid data and intentionally calls `bpf_copy_from_user()` to prove sleepable-helper allowance, `bdev_free_security` deletes state, and `bdev_alloc_security` increments `alloc_count`. Risk focus is correct event correlation by `bd_dev` and hook sleepability.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_cgroup.c`
Purpose: cgroup-attached LSM policy tests with cgroup local storage. `socket_post_create` and `socket_bind` enforce AF_PACKET rules and sockopt behavior, `sk_alloc_security` denies AF_UNIX unless other major LSMs are present, and `inet_csk_clone` sets accepted-socket priority; all successful paths touch `cgroup_storage`. Study note: return conventions here follow cgroup LSM semantics, not regular LSM conventions.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_cgroup_nonvoid.c`
Purpose: tiny test for a cgroup LSM hook that is conceptually void-like from a policy perspective. The function returns `0` from `inet_csk_clone`; the file exists to validate interface handling rather than logic. Integration role is negative coverage around return-type expectations.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_tailcall.c`
Purpose: tests tail calls from an LSM entry program through a `BPF_MAP_TYPE_PROG_ARRAY`. `lsm_kernfs_init_security_entry` does `bpf_tail_call_static(ctx, &jmp_table, 0)` toward a second program. Study note: the interesting part is program-type compatibility for tail-call targets, not the trivial return bodies.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lwt_misc.c`
Purpose: lightweight-tunnel helper smoke test. It builds a minimal IPv4 header and calls `bpf_lwt_push_encap()` in `lwt_xmit`, expecting success even though no explicit dst setup is present in the program. Risk focus is helper behavior in an edge configuration.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_excl.c`
Purpose: map-access exclusivity test scaffold. Both programs update the same array map `excl_map`; the expected allow/deny distinction is encoded externally by how the selftest loads/attaches them, not by local code. Study note: this file alone does not explain the policy; it just provides two named call sites.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_in_map_btf.c`
Purpose: validates BTF-rich values inside map-in-map setups. An outer array-of-maps yields an inner array whose value contains a list head and spin lock; on a matching PID, the program allocates `node_data` and pushes it into the inner value’s list once. Risk focus is verifier understanding of BTF-described inner-map value layout.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr.c`
Purpose: main positive suite for `__kptr` and `__kptr_untrusted` in plain maps, local storage, and map-in-map. It defines many map types over `struct map_value`, exercises direct load/store class transitions, `bpf_kptr_xchg`, trusted vs RCU vs untrusted access, and explicit refcount tracking through `test_map_kptr_ref*` and task-storage variants. Study note: this is the reference file for how map-held kptrs are expected to behave across storage classes.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr_fail.c`
Purpose: negative verifier suite for map kptr access. It covers bad access size/alignment, variable offsets, illegal `bpf_kptr_xchg` targets, wrong-type exchanges, untrusted/trusted class misuse, indirect helper/global-function access through kptr-containing structs, leaked refs, nullable xchg arguments, and scalar stores into kptr slots. Integration role: failure-spec for the APIs used positively in `map_kptr.c`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr_race.c`
Purpose: race/UAF regression tests for kptrs after hash-element or storage deletion. It writes ref kptrs into hash/percpu-hash/sk-storage values, deletes the container, then touches the stale pointer again; helper probes on `bpf_map_put`, `htab_map_free`, and `bpf_sk_storage_map_free` let user space detect when the targeted map was actually freed. Risk focus is leaked refs and stale writable access after deletion.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_percpu_stats.c`
Purpose: seq iterator over BPF maps that prints the aggregated element count for a chosen `target_id`. It depends on ksym `bpf_map_sum_elem_count()` and `iter/bpf_map`. Study note: compact example of combining BPF iterators with seq output and a kernel ksym.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_ptr_kern.c`
Purpose: extensive CO-RE/preserve-access-index introspection of kernel-internal map structs through direct map symbol addresses. It mirrors many internal map layouts, validates metadata fields, does a few runtime checks (`count.counter`, inner-map lookup, ringbuf positions), and records failure context in `g_map_type`/`g_line`. Risks: highly ABI-sensitive by design; user space must set `page_size` for the ringbuf case.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mem_rdonly_untrusted.c`
Purpose: tests the `rdonly_untrusted_mem` pointer class from BTF-id-derived memory and `bpf_rdonly_cast()`. Positive cases do loads of varying size/alignment, ignore offset tracking in a long loop, mix different rdonly sources, and prove null checks work; negative cases reject writes, atomics, passing rdonly memory to trusted kfuncs or helpers, and helper-arg type mismatches. Study note: this file is the clearest source for the intended semantics of `rdonly_untrusted_mem`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/metadata_unused.c`
Purpose: emits `.rodata` metadata symbols that the program never references. The single program returns `0`. Integration role: contrast case for loader/linker metadata retention behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/metadata_used.c`
Purpose: same setup as `metadata_unused.c`, but `prog()` references `bpf_metadata_b` in its return expression. Study note: this pair isolates “referenced vs unreferenced metadata” behavior cleanly.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/missed_kprobe.c`
Purpose: recursion/missed-event test where a kprobe handler triggers another kprobed function via `bpf_kfunc_common_test()`. The `fentry` trigger just causes the target function to run. Risk focus is whether nested probe-triggered execution is suppressed correctly.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/missed_kprobe_recursion.c`
Purpose: larger recursion matrix for missed-kprobe handling. It mixes classic kprobe, `kprobe.multi`, and `kprobe.session` attachments on `bpf_kfunc_common_test`, while another probe path triggers that function. Study note: this expands the recursion test across all major kprobe attach styles.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/missed_tp_recursion.c`
Purpose: recursion test through tracepoints instead of kfuncs. A kprobe on `bpf_fentry_test1` calls `bpf_printk()`, and three tracepoint programs are attached to `bpf_trace_printk`. Risk focus is suppressing or handling tracepoint recursion caused by helpers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mmap_inner_array.c`
Purpose: tests lookup and write through an `MMAPABLE` inner array reached via a hash-of-maps. For a matching PID and only once, it looks up the inner map by PID key, writes `match_value` at key `0`, and records progress in `pid_match`, `outer_map_match`, and `done`. Study note: external setup must populate the outer hash entry.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/modify_return.c`
Purpose: positive sequencing tests for `fentry`, `fmod_ret`, and `fexit` on two different target function signatures. Globals track call order and whether `fexit` observes either the original callee return or the modified return supplied by `fmod_ret`, gated by `test_pid`. Integration role: this is the main behavioral reference for BPF modify-return tracing.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_bpf.h`
Purpose: helper header for MPTCP selftests. It recreates list traversal helpers with `can_loop` in the condition and defines `mptcp_for_each_subflow()` plus `mptcp_subflow_tcp_sock()`. Study note: the additions are there to make open-coded kernel-list traversal verifier-friendly.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_sock.c`
Purpose: sockops test for distinguishing TCP vs MPTCP sockets and storing state in `sk_storage`. On `BPF_SOCK_OPS_TCP_CONNECT_CB`, it uses CO-RE to detect `is_mptcp`, optionally converts to `mptcp_sock`, and stores token/CA-name/first-subflow info; a separate fentry on `mptcp_pm_new_connection` records the token for client-side connects. Risks: behavior depends on MPTCP-specific BTF layout and that specific sockops callback.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_sockmap.c`
Purpose: integrates MPTCP-related sockops with a sockmap redirect path. `mptcp_sockmap_inject()` inserts accepted sockets into `sock_map` when `local_port` matches `trace_port`, storing `helper_ret`; `mptcp_sockmap_redirect()` redirects stream-verdict skbs to `redirect_idx`. Study note: this is mostly plumbing for socket-map update/redirect behavior, with external control via globals.
