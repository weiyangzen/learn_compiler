## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_vlan.c`
Purpose: XDP/TC selftest sample for VLAN parsing, dropping, rewriting, and header removal. Important symbols: `parse_eth_frame()` fills `struct parse_pkt`; XDP entrypoints `xdp_drop_vlan_4011`, `xdp_vlan_change`, `xdp_vlan_remove_outer`, `xdp_vlan_remove_outer2`; TC entrypoint `tc_vlan_push`. Dependencies/integration: relies on XDP metadata, `bpf_xdp_adjust_head()`, `bpf_skb_vlan_push()`, and section names (`xdp`, `tc`) to exercise attach-type behavior. Risks/study: packet bounds checks are manual; VLAN offload must be disabled or tests won’t see inline tags; `xdp_vlan_remove_outer*` depend on careful header shifting semantics and the fact that encapsulated proto overwrites `ethhdr->h_proto`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_frags_helpers.c`
Purpose: minimal cpumap helper program set, including fragment-aware attach sections. Important symbols: `cpu_map` (`BPF_MAP_TYPE_CPUMAP`), `xdp_dummy_cm` in `SEC("xdp/cpumap")`, and `xdp_dummy_cm_frags` in `SEC("xdp.frags/cpumap")`. Integration role: verifies loader/verifier handling of cpumap programs with and without frags support. Risks/study: no functional logic; the real test point is section naming and attach-type compatibility.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_helpers.c`
Purpose: cpumap redirect and cpumap program behavior test. Important symbols: `cpu_map`, `xdp_redir_prog()` using `bpf_redirect_map()`, `xdp_dummy_cm()` checking `bpf_get_smp_processor_id()` and `ctx->ingress_ifindex`, and `redirect_count` as observable state. Dependencies/integration: exercises ordinary XDP, cpumap programs, and `xdp.frags/cpumap` attach sections. Risks/study: `redirect_count++` is non-atomic and only meaningful in controlled test conditions; `IFINDEX_LO` is hard-coded test configuration.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_devmap_frags_helpers.c`
Purpose: minimal devmap program set with fragment-aware attach section coverage. Important symbols: `dm_ports` (`BPF_MAP_TYPE_DEVMAP`), `xdp_dummy_dm`, `xdp_dummy_dm_frags`. Integration role: validates devmap entry programs and `xdp.frags/devmap` section acceptance. Risks/study: pure attach-type coverage; no redirect logic here.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_devmap_helpers.c`
Purpose: devmap redirect helper coverage plus valid/invalid devmap program section handling. Important symbols: `dm_ports`, `xdp_redir_prog()` using `bpf_redirect_map()`, intentionally invalid `xdp_dummy_prog` under plain `SEC("xdp")`, and valid `xdp_dummy_dm` under `SEC("xdp/devmap")` that logs ingress/egress ifindex and packet length. Dependencies/integration: uses `bpf_trace_printk()` and devmap-specific section names to test loader/verifier rules. Risks/study: `bpf_trace_printk()` is only for observability; correctness hinge is expected attach type encoded in SEC string.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer.c`
Purpose: comprehensive BPF timer selftest covering array/hash/LRU maps, absolute timers, CPU-pinned timers, cancellation semantics, callback rearming, eviction, async cancel, and NMI race cases. Important symbols: multiple timer-bearing maps (`hmap`, `hmap_malloc`, `array`, `lru`, `abs_timer`, `race_array`), callbacks `timer_cb1/2/3`, `timer_cb_pinned`, race helpers, and status globals `err`, `ok`, `*_hits`, `*_check`. Dependencies/integration: uses `fentry`, `syscall`, and `perf_event` programs to seed timers and observe async contexts; exercises `bpf_timer_init/start/cancel/cancel_async/set_callback` and map lifetime interactions. Risks/study: many assertions are encoded as bit flags in `err/ok`; several checks intentionally probe edge cases like self-cancel deadlock avoidance, LRU reuse, map deletion during callbacks, and NMI-safe async cancellation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_crash.c`
Purpose: regression test for corrupted timer pointers embedded in map values. Important symbols: `amap` and `hmap` with `struct map_elem { bpf_timer; bpf_spin_lock; }`, globals `pid` and `crash_map`, and `sys_enter` on `fentry/do_nanosleep`. Dependencies/integration: overwrites a map value with a crafted pointer-like payload, then triggers array-map replacement cleanup or explicit `bpf_timer_cancel()` for hash maps. Risks/study: intentionally hostile state mutation; useful for studying timer cleanup paths on map update/delete.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_failure.c`
Purpose: negative verifier test ensuring timer callbacks must return precise zero. Important symbols: `timer_map`, naked callback `timer_cb_ret_bad()`, and `test_bad_ret` annotated with `__failure` plus expected verifier log fragments. Dependencies/integration: uses `bpf_timer_set_callback()` inside `fentry/bpf_fentry_test1` and `bpf_misc.h` test annotations. Risks/study: this is verifier-only; the key point is precision tracking on `R0` across a branch and callback exit.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_interrupt.c`
Purpose: checks interrupt-context properties of timer callbacks. Important symbols: globals `preempt_count`, `in_interrupt`, `in_interrupt_cb`; array map `array`; callback `timer_in_interrupt()` calling `get_preempt_count()` and `bpf_in_interrupt()`. Dependencies/integration: attaches on `fentry/bpf_fentry_test1` to initialize and start a timer. Risks/study: behavior is context-sensitive; the file is mainly an observability probe for interrupt-state propagation into callbacks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_lockup.c`
Purpose: deadlock regression test for two CPU-pinned timers cancelling each other from callbacks. Important symbols: `timer1_map`, `timer2_map`, `timer_cb1`, `timer_cb2`, and error globals `timer1_err`, `timer2_err`. Dependencies/integration: TC programs arm each timer with `BPF_F_TIMER_CPU_PIN`, then callbacks look up and cancel the opposite timer. Risks/study: important edge case is nested timer-cancel interaction under pinned execution; errors are surfaced by return codes.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_mim.c`
Purpose: timer-in-map-in-map coverage, proving callbacks can operate on timers stored in an inner map retrieved from an outer array-of-maps. Important symbols: inner hash map `inner_htab`, outer map `outer_arr`, callbacks `timer_cb1/2`, and counters `err`, `ok`, `cnt`. Dependencies/integration: `fentry/bpf_fentry_test1` retrieves the inner map with `bpf_map_lookup_elem(&outer_arr, ...)`, inserts an element, initializes its embedded timer, and alternates callbacks. Risks/study: good file for map-in-map pointer provenance; callback validates `map` and `key` by doing a lookup with callback arguments.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_mim_reject.c`
Purpose: negative map-in-map timer test where a timer is initialized with the wrong inner map pointer. Important symbols: `inner_map`, `inner_map2`, timer-bearing inner hash value, and `test1`. Dependencies/integration: retrieves two inner-map pointers from `outer_arr`, stores the value in one, but calls `bpf_timer_init()` with the other. Risks/study: expected failure is about map/timer ownership matching; section itself is ordinary `fentry`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_start_deadlock.c`
Purpose: regression test that calling `bpf_timer_start()` from an `hrtimer_start` tracepoint on the same BPF timer does not deadlock. Important symbols: `timer_map`, globals `in_timer_start` and `tp_called`, tracepoint program `tp_hrtimer_start`, syscall program `start_timer`. Dependencies/integration: `start_timer` arms the timer twice so the second kernel `hrtimer_start()` emits `was_armed=1`; tracepoint handler re-enters `bpf_timer_start()`. Risks/study: NULL check is intentionally omitted per comment; test is about lock ordering rather than timer payload behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_start_delete_race.c`
Purpose: race test between repeated timer start and repeated map element deletion. Important symbols: `timer_map`, `ITER_CNT`, callback `timer_cb`, syscall programs `start_timer` and `delete_elem`, and `cb_cnt`. Dependencies/integration: array map element is repeatedly reinitialized and armed while another program repeatedly deletes key `0`. Risks/study: intended detector is runtime memory tooling like KASAN; verifier acceptance is not the main point.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/token_kallsyms.c`
Purpose: simple token/kallsyms-related program with a weak subprogram call. Important symbols: weak `token_ksym_subprog()` and `xdp_main()` returning its result. Dependencies/integration: XDP section plus weak symbol resolution behavior are the only visible mechanisms. Risks/study: useful for symbol-export/token tests; logic is intentionally trivial.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/token_lsm.c`
Purpose: LSM hooks controlling BPF token capability and command authorization for the current test PID. Important symbols: globals `my_pid`, `reject_capable`, `reject_cmd`; LSM programs `token_capable` and `token_cmd`. Dependencies/integration: relies on `lsm/bpf_token_capable` and `lsm/bpf_token_cmd` attach points plus `bpf_get_current_pid_tgid()`. Risks/study: return `-1` is the denial mechanism; gating is explicitly PID-local to avoid global side effects during tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/trace_dummy_st_ops.c`
Purpose: tracing test for reading a traced struct-ops argument through a pointer chain. Important symbols: global `val` and `fentry_test_1` on `test_1`, which first reads the pointer target then the inner `val` field with `bpf_probe_read_kernel()`. Dependencies/integration: depends on fentry tracing and kernel memory read helper behavior. Risks/study: highlights that traced struct-ops args arrive as kernel pointers requiring explicit safe reads.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/trace_printk.c`
Purpose: validates `bpf_trace_printk()` handling of ASCII, UTF-8, and invalid format-specifier bytes. Important symbols: globals capturing return values and run counts; format strings `fmt`, `utf8_fmt`, `invalid_spec_fmt`; `sys_enter` fentry hook on nanosleep. Dependencies/integration: uses `SYS_PREFIX` from `bpf_misc.h` to pick syscall symbol. Risks/study: the negative case is specifically non-ASCII byte after `%`; returns are observable test outputs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/trace_vprintk.c`
Purpose: validates variadic printk helper behavior and NULL-data error handling. Important symbols: `trace_vprintk_ret`, `null_data_vprintk_ret`, `trace_vprintk_ran`; `sys_enter` calling `__bpf_vprintk()` and `bpf_trace_vprintk()`. Dependencies/integration: attaches via fentry on nanosleep; also uses `bpf_printk("\t")` as a compile-only smoke test. Risks/study: main edge case is non-NULL format with NULL argument buffer.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_failure.c`
Purpose: negative tracing attach coverage. Important symbols: optional attach sections `?fentry/...` and `?fexit/...` for `bpf_spin_lock`, `bpf_spin_unlock`, `__rcu_read_lock`, and `do_exit`. Dependencies/integration: section syntax indicates attach failures are tolerated/expected by the test harness. Risks/study: file is about forbidden or nonsensical tracing targets, not runtime logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_struct.c`
Purpose: ABI/argument-passing test for tracing functions with struct and union arguments, including by-value structs spanning multiple registers and flexible arrays. Important symbols: local replica structs/unions, many global capture variables (`t1_*`, `t2_*`, `ut1_*`, etc.), and paired `fentry`/`fexit` programs for `bpf_testmod_test_struct_arg_*`. Dependencies/integration: uses `BPF_PROG2`, `bpf_get_func_arg_cnt()`, and `bpf_get_func_arg()` to inspect raw registerized arguments. Risks/study: useful for studying how BPF tracing reconstructs by-value composite arguments across registers and return hooks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_struct_many_args.c`
Purpose: continuation of tracing ABI tests for functions with many scalar and struct arguments. Important symbols: local struct layouts, capture globals `t7_*`, `t8_*`, `t9_*`, and paired `fentry`/`fexit` programs for testmod functions `*_7` through `*_9`. Dependencies/integration: depends on test module function signatures and register assignment across long argument lists. Risks/study: focus on where struct arguments appear once the call already consumes many argument registers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/trigger_bench.c`
Purpose: benchmark trigger matrix for many attach types. Important symbols: cacheline-aligned `hits[MAX_CPUS]`, `stack_heap` percpu array, `inc_counter()`, `do_stacktrace()`, and a large set of probe programs (`uprobe`, `raw_tp`, `kprobe`, `fentry`, `fmod_ret`, `tp`, `usdt`). Dependencies/integration: uses optional `?` sections so one object can back multiple benchmark modes; optionally exercises `bpf_get_stack()` and a weak kfunc `bpf_modify_return_test_tp`. Risks/study: behavior is intentionally synthetic; `CPU_MASK`/`MAX_CPUS` must match benchmark harness expectations.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/twfw.c`
Purpose: verifier regression around bounded indexing into a one-word mask array using a rule sequence number. Important symbols: `TWFW_MAX_TIERS`, maps `rules` and `tiers`, and `twfw_verifier()` in `cgroup_skb/ingress`. Dependencies/integration: array-map lookups feed a conditional `tier->mask[rule->seqnum / 64]` guarded by `rule->seqnum < TWFW_MAX_TIERS`. Risks/study: key issue is proving `rule->seqnum / 64` is always `0`; macro value and comment show the intended verifier boundary.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/type_cast.c`
Purpose: exercises kernel-context casting and CO-RE casts. Important symbols: task storage map `enter_id`, globals capturing device and skb fields, `md_xdp()` using `bpf_cast_to_kern_ctx()`, `md_skb()` using `bpf_core_cast()`, `untrusted_ptr()` casting `task_struct *`, and `kctx_u64()`. Dependencies/integration: depends on `vmlinux.h`, CO-RE field access, and kfunc declarations from `bpf_kfuncs.h`. Risks/study: this is about verifier trust and pointer typing, especially when converting generic BPF contexts into kernel internal structs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/udp_limit.c`
Purpose: cgroup socket lifecycle test that limits concurrent UDP sockets and tracks storage cleanup. Important symbols: globals `invocations`, `in_use`; `sk_map` (`BPF_MAP_TYPE_SK_STORAGE`); programs `sock` and `sock_release`. Dependencies/integration: uses `bpf_sk_storage_get()` with create flag in `cgroup/sock_create` and lookup in `cgroup/sock_release`. Risks/study: comment notes release hook is not run when create hook rejects the socket; `in_use` therefore models policy-sensitive lifecycle asymmetry.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uninit_stack.c`
Purpose: verifier tests for uninitialized stack reads and stack-state transitions after helper calls. Important symbols: naked programs `read_uninit_stack_fixed_off`, `read_uninit_stack_var_off`, `helper_uninit_to_misc`, and local helper `dummy()`. Dependencies/integration: uses raw BPF assembly plus `__msg` annotations from `bpf_misc.h`. Risks/study: important cases are fixed vs variable offsets, wrong-size spill/read handling, and conversion of uninitialized stack bytes to `STACK_MISC` after `bpf_probe_read_user()`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/unsupported_ops.c`
Purpose: negative struct-ops attach test. Important symbols: program `unsupported_ops` marked `__failure` and `.struct_ops.link` instance `testmod` assigning `.unsupported_ops`. Dependencies/integration: depends on test kmod ABI in `bpf_testmod.h`. Risks/study: loader/verifier should reject attach to a struct-ops member not supported by the target ops type.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/update_map_in_htab.c`
Purpose: load-time definition coverage for `HASH_OF_MAPS` with and without preallocation. Important symbols: inner array-map template `inner_map`, outer maps `outer_htab_map` and `outer_alloc_htab_map`. Dependencies/integration: no programs; this object exists to validate map definition/creation semantics. Risks/study: only visible test surface is map metadata.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi.c`
Purpose: functional coverage for multi-uprobes, multi-uretprobes, sleepable multi-uprobes, attach cookies, PID filtering, and USDT coexistence. Important symbols: function-address globals, result counters, PID filters, cookie flag `test_cookie`, `user_ptr`, helper `uprobe_multi_check()`, probe programs across `uprobe.multi`, `uretprobe.multi`, `*.s`, and `usdt`. Dependencies/integration: uses `bpf_get_func_ip()`, `bpf_get_attach_cookie()`, `bpf_copy_from_user()`, and USDT headers. Risks/study: result routing depends on both probed function address and optional cookie value; sleepable variants additionally validate user memory copy.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_bench.c`
Purpose: minimal benchmark counter for multi-uprobe overhead. Important symbols: global `count` and `uprobe_bench` attached to `uprobe_multi_func_*` in a local test binary path. Integration role: benchmark harness increments one counter per hit. Risks/study: path-specific section string is part of the test contract.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_consumers.c`
Purpose: multiple-consumer behavior for `uprobe.multi` and `uprobe.session`. Important symbols: `uprobe_result[4]` and four tiny probe programs, with `uprobe_3` returning `1`. Dependencies/integration: mixes multi and session consumers in one object. Risks/study: non-zero return from a session consumer is likely part of the session-flow semantics under test.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_pid_filter.c`
Purpose: PID-filter correctness for multiple independent `uprobe.multi` consumers. Important symbols: `pids[3]`, `test[3][2]`, `update_pid()`, and `uprobe_multi_{0,1,2}`. Dependencies/integration: each consumer checks whether current PID matches its expected slot. Risks/study: output array stores match/mismatch counts, making bad filter application easy to detect.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session.c`
Purpose: session-uprobe behavior across wildcarded functions, including return-session pruning and sleepable user-copy validation. Important symbols: function-address globals, `uprobe_session_result[3]`, `uprobe_multi_check()`, `bpf_session_is_return()`, and `uprobe_sleepable()`. Dependencies/integration: uses `uprobe.session//proc/self/exe:...` and `.s` variant. Risks/study: return probes are intentionally continued only for one function address; session return value controls session propagation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_cookie.c`
Purpose: validates per-session cookie storage across entry/return of single-function session uprobes. Important symbols: `check_cookie()`, `bpf_session_cookie(ctx)`, and result globals per function. Dependencies/integration: each entry stores a function-specific value into the session cookie; return side checks it. Risks/study: failure mode is cross-session contamination or incorrect return-session association.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_recursive.c`
Purpose: session-cookie behavior under recursive session uprobes. Important symbols: `idx_entry`, `idx_return`, `test_uprobe_cookie_entry`, `test_uprobe_cookie_return`, and `check_cookie()`. Dependencies/integration: attached to a recursive user function; uses `bpf_session_cookie()` and `bpf_session_is_return()`. Risks/study: key point is per-recursion cookie stack handling and ordering of returns.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_single.c`
Purpose: multiple consumers on the same single-function `uprobe.session` target. Important symbols: `uprobe_session_result[3]`, PID filter, `uprobe_multi_check()`, and three programs on `uprobe_multi_func_1`. Dependencies/integration: return value controls which consumers continue into return handling. Risks/study: only consumer index `1` should observe return behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_usdt.c`
Purpose: minimal USDT counter for multi-uprobe test coverage. Important symbols: global `count` and `usdt0`. Integration role: confirms USDT probe hit accounting with this object layout. Risks/study: intentionally trivial.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_verifier.c`
Purpose: verifier-only checks for allowed return values from `uprobe.session` programs. Important symbols: two `__success` programs returning `0` and `1`, and one `__failure` program returning `2` with expected message. Dependencies/integration: relies on `bpf_misc.h` annotations only. Risks/study: the rule under test is that session uprobes may only return `0` or `1`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_syscall.c`
Purpose: captures raw `pt_regs` passed to a plain uprobe. Important symbols: global `regs` and `probe()` copying `ctx` into it. Dependencies/integration: no tracing helpers beyond the implicit uprobe context. Risks/study: useful as ABI sanity check for syscall/uprobes context layout.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_syscall_executed.c`
Purpose: unified hit counter for several user-probe attach styles. Important symbols: global `executed`, PID filter `pid`, and programs `BPF_UPROBE`, `BPF_URETPROBE`, `uprobe.multi`, `uretprobe.multi`, `uprobe.session`, `usdt`. Dependencies/integration: each program increments the same counter when current PID matches. Risks/study: isolates “was probe executed” from attach-style differences.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uptr_failure.c`
Purpose: negative verifier coverage for `uptr` fields in task storage values. Important symbols: task-storage map `datamap`, several failing programs (`uptr_write`, `uptr_write_nested`, `uptr_no_null_check`, `uptr_kptr_xchg`, `uptr_obj_new`), and `struct value_type` from `uptr_test_common.h`. Dependencies/integration: uses task storage, `bpf_kptr_xchg()`, and `bpf_obj_new/drop()`. Risks/study: main rules are “cannot store to uptr”, “must NULL-check before dereference”, and “uptr is not a kptr”.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uptr_map_failure.c`
Purpose: map-definition-only rejection tests for invalid `uptr`-containing task storage value layouts. Important symbols: three task-storage maps using `large_uptr`, `empty_uptr`, and `kstruct_uptr`. Integration role: loader/verifier should reject based on value type metadata. Risks/study: no code paths; type layout is the test.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uptr_update_failure.c`
Purpose: load-only test around locked update access to a task-storage value containing an `uptr`. Important symbols: task-storage map `datamap` with `struct value_lock_type`, spin lock usage, and `udata->result` computation. Dependencies/integration: uses `bpf_spin_lock()` around reading the `uptr` field. Risks/study: comment says “not used”; the value is in verifier/load semantics for `uptr` under locked access rather than runtime behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uretprobe_stack.c`
Purpose: captures user stacks at uprobe/uretprobe/USDT entry and return, including recursion cases. Important symbols: multiple stack buffers and length globals, `BPF_UPROBE`/`BPF_URETPROBE`/`BPF_USDT` programs on targets `1` through `4`, and static `recur` flags for `target_1`. Dependencies/integration: uses `bpf_get_stack(..., BPF_F_USER_STACK)`. Risks/study: recursive entry/return ordering is explicitly tested; no map state, only globals.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/user_ringbuf_fail.c`
Purpose: negative verifier coverage for `bpf_user_ringbuf_drain()` callback rules. Important symbols: `user_ringbuf`, `ringbuf`, numerous invalid callbacks (bad dynptr pointer arithmetic, write attempts, NULL context deref, illegal release of const dynptr, invalid return code, dynptr reinit). Dependencies/integration: every `?raw_tp` program is marked `__failure` with an expected verifier message. Risks/study: strong reference for dynptr ownership/immutability rules inside user-ringbuf drain callbacks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/user_ringbuf_success.c`
Purpose: positive end-to-end user ring buffer protocol tests plus basic drain/read coverage. Important symbols: `user_ringbuf`, `kernel_ringbuf`, process filter globals, `record_sample()`, protocol handlers `read_protocol_msg()` and `publish_next_kern_msg()`, and counters `read`, `kern_mutated`, `user_mutated`, `expected_user_mutated`. Dependencies/integration: attached to syscall fentry hooks; uses `bpf_user_ringbuf_drain()`, `bpf_dynptr_read()/data()`, `bpf_loop()`, and kernel ringbuf reserve/submit helpers. Risks/study: the protocol test checks both directions: user messages mutate kernel-side state, then kernel publishes the next expected messages.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_align.c`
Purpose: verifier range/alignment regression suite, mostly raw-assembly programs with expected state logs. Important symbols: naked tests like `mov`, `shift`, `unknown_shift`, `packet_variable_offset`, `dubious_pointer_arithmetic`, using helper macros to load packet pointers and unknown scalars. Dependencies/integration: TC section plus many `__msg` expectations from `bpf_misc.h`. Risks/study: this file is about verifier math state, especially `var_off`, fixed offsets, and packet-pointer alignment after scalar arithmetic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_and.c`
Purpose: verifier tests around bitwise AND on scalar/map-offset reasoning. Important symbols: hash map `map_hash_48b`, failing naked programs for negative-number masking and range-check issues, and succeeding `known_subreg_with_unknown_reg`. Dependencies/integration: relies on `bpf_map_lookup_elem()` and verifier annotations. Risks/study: central theme is whether AND/refinement preserves safe bounds for later pointer arithmetic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena.c`
Purpose: large arena-kfunc verifier/runtime suite covering allocation, free, reserve, iterator use, locking, and pointer-arithmetic typing for `__arena` pointers. Important symbols: mmapable `arena` map with `map_extra`, many `basic_alloc*`/`basic_reserve*`/`iter_maps*`/pointer-arithmetic tests, private BPF lock, and inline asm tests for arena pointer algebra. Dependencies/integration: uses `bpf_experimental.h`, `bpf_arena_common.h`, iterator contexts, and feature-guarded `__BPF_FEATURE_ADDR_SPACE_CAST`. Risks/study: split between sleepable `syscall` and non-sleepable `socket` coverage; key study points are address-space typing, reserve-vs-allocate semantics, and verifier trust of `struct bpf_map *`.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_globals1.c`
Purpose: tests arena-backed global data placement near the end of the arena and relocation correctness. Important symbols: large mmapable `arena`, `volatile char __arena global_data[GLOBAL_PAGES][PAGE_SIZE]`, and programs `check_reserve1` and `check_relocation`. Dependencies/integration: uses `arena_base()` and `bpf_arena_reserve_pages()`. Risks/study: verifies libbpf/global-data relocation into arena space and that reserved non-global region stops at the expected offset.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_globals2.c`
Purpose: complementary arena-global test where globals fill the entire arena from offset `0`. Important symbols: `arena`, `char __arena global_data[...]`, and `check_reserve2`. Dependencies/integration: `bpf_arena_reserve_pages()` should fail on the first page because globals already occupy it. Risks/study: specifically covers the offset-zero edge case.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_large.c`
Purpose: large-arena runtime/verifier suite for 4GB-scale allocation, reserved-page access, overlap rejection, mixed free of reserved+allocated pages, allocator gap-filling behavior, and large batch allocation. Important symbols: huge `arena`, tests `big_alloc1/2/3`, `access_reserved`, `request_partially_reserved`, `free_reserved`, helper `alloc_pages()`, and global `page[]`. Dependencies/integration: again gated by `__BPF_FEATURE_ADDR_SPACE_CAST`. Risks/study: useful for allocator algorithm behavior, guard-page semantics, and large request batching.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_array_access.c`
Purpose: extensive verifier suite for map value bounds, array index refinement, read-only/write-only map permissions, and constant-key elision behavior. Important symbols: several maps (`map_array_ro`, `map_array_wo`, `map_array_pcpu`, `map_array`, `map_hash_48b`) and a mix of naked assembly and C tests. Dependencies/integration: relies heavily on `bpf_map_lookup_elem()` plus `bpf_misc.h` expectation macros. Risks/study: key topics are in-bounds proof for variable indices, permission flags `BPF_F_RDONLY_PROG`/`BPF_F_WRONLY_PROG`, and when constant stack keys allow nullness elision.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_async_cb_context.c`
Purpose: verifies sleepability rules of async callback contexts for timers, workqueues, and task work. Important symbols: three maps (`timer_map`, `wq_map`, `task_work_map`), callbacks `timer_cb`, `wq_cb`, `task_work_cb`, and paired sleepable/non-sleepable attach programs. Dependencies/integration: uses `bpf_copy_from_user()` as the sleepable helper under test; timer callbacks are expected non-sleepable, workqueue/task-work callbacks sleepable. Risks/study: clear reference for callback-context rules independent of originating program sleepability.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_basic_stack.c`
Purpose: core verifier stack-safety regression tests. Important symbols: `map_hash_8b` and naked programs for out-of-bounds stack writes, uninitialized stack reads, invalid FP arithmetic, and misaligned stack access. Dependencies/integration: uses `bpf_map_lookup_elem()` in some cases to force stack-key reads. Risks/study: foundational verifier behavior; especially note subtraction from `r10` into another register vs direct `r10 - imm` access.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bitfield_write.c`
Purpose: CO-RE bitfield read/write roundtrip tests. Important symbols: `struct core_reloc_bitfields` with signed/unsigned bitfields and four TC programs using `BPF_CORE_WRITE_BITFIELD` and `BPF_CORE_READ_BITFIELD`. Dependencies/integration: depends on external BTF object `btf__core_reloc_bitfields.bpf.o` via `__btf_path`. Risks/study: good compact reference for CO-RE bitfield relocation and sign-handling.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bits_iter.c`
Purpose: verifier/runtime suite for `bpf_iter_bits` kfunc iterator semantics. Important symbols: weak kfunc declarations `bpf_iter_bits_new/next/destroy`, `bits_array[511]`, failure programs for missing destroy/uninitialized iterator, and many success cases using `bpf_for_each(bits, ...)`. Dependencies/integration: uses iterator helpers from `task_kfunc_common.h`. Risks/study: important limits are `511` words max, NULL/bad-address handling, and the requirement to destroy initialized iterators.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds.c`
Purpose: very broad verifier bounds-analysis regression suite for pointer arithmetic, signed/unsigned interactions, truncation, overflow, tnum refinement, loop comparisons, and branch pruning. Important symbols: `map_hash_8b` and a large set of naked programs with descriptive names and expected verifier logs. Dependencies/integration: raw assembly, map lookups, packet access, and helper calls like `bpf_get_prandom_u32()`/`bpf_skb_store_bytes()`. Risks/study: this file is a primary reference for scalar range deduction rules; most programs are about verifier state, not runtime semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_deduction.c`
Purpose: focused verifier tests for deducing scalar bounds from comparisons with constants before pointer arithmetic. Important symbols: ten naked programs `deducing_bounds_from_const_*`. Dependencies/integration: mostly bare assembly, with one helper call in test 10 to destroy known bounds. Risks/study: emphasizes when constant comparisons do or do not make pointer subtraction/addition provably safe.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_deduction_non_const.c`
Purpose: focused verifier tests for bounds deduction from comparisons involving non-constant scalars, across both 64-bit and 32-bit jump forms and signed/unsigned variants. Important symbols: thirty naked programs `deducing_bounds_from_non_const_*`, all driven by `bpf_ktime_get_ns()`. Dependencies/integration: verifier-only, no maps. Risks/study: useful matrix for understanding how relational ops refine ranges when one operand is another scalar register rather than an immediate.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_mix_sign_unsign.c`
Purpose: negative/positive verifier tests for combining signed and unsigned bounds when using scalars as map offsets or helper size arguments. Important symbols: `map_hash_8b` and fifteen naked programs `signed_and_unsigned_variant_*`. Dependencies/integration: uses `bpf_ktime_get_ns()`, `bpf_map_lookup_elem()`, and in one case `bpf_skb_load_bytes()`. Risks/study: recurring failure is “unbounded min value”; the interesting part is how mixed signed/unsigned comparisons fail to sufficiently constrain negative offsets.
