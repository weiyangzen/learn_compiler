## `sources/bpf-next/kernel/printk/printk_ringbuffer.c`
Purpose: lockless printk record store built from two coupled rings: a descriptor ring (`prb_desc_ring`) for metadata/state and a text-data ring (`prb_data_ring`) for payload blocks.

Important symbols/configuration: `desc_reserve()`, `data_alloc()`, `prb_reserve()`, `prb_commit()`, `prb_final_commit()`, `prb_read_valid()`, `prb_first_seq()`, `prb_next_seq()`, and `prb_init()` are the main lifecycle API. Descriptor states are `reserved`, `committed`, `finalized`, `reusable`, plus pseudo-state `miss`. Macros like `DESC_SV()`, `DESC_ID()`, `DATA_INDEX()`, `FAILED_LPOS`, and `EMPTY_LINE_LPOS` encode IDs and special logical positions.

Dependencies: relies on `printk_ringbuffer.h` types/macros, Linux atomics, IRQ save/restore, SMP memory barriers, and internal printk helpers such as `panic_on_this_cpu()`, `debug_non_panic_cpus`, and `legacy_allow_panic_sync`.

Integration role: this is the core implementation behind printk’s in-kernel record buffering. Writers reserve/commit records with IRQs disabled across the critical reserve/commit window; readers do non-blocking sequence-based traversal over finalized records.

Risks: correctness is barrier-heavy and ABA-sensitive, especially on 32-bit wraparound paths. Data/descriptor recycling is intentionally racy but validated through back-pointers and queried states; small mistakes here would produce silent log corruption or reader stalls. `prb_reserve_in_last()` is subtle because it reopens only the newest committed record and depends on caller identity plus head stability.

Study notes: the file is structured around descriptor lifecycle, text-block lifecycle, then public writer/reader APIs. The large docblock and `LMM(function:letter)` labels are essential for understanding the intended memory-order proofs; follow `desc_read()`, `desc_reserve()`, `data_push_tail()`, and `_prb_commit()` first.

## `sources/bpf-next/kernel/printk/printk_ringbuffer.h`
Purpose: public/internal interface for the printk ringbuffer data model, bootstrap rules, and writer/reader API.

Important symbols/configuration: `struct printk_info`, `struct printk_record`, `struct prb_desc`, `struct prb_data_ring`, `struct prb_desc_ring`, `struct printk_ringbuffer`, and `struct prb_reserved_entry` define the ABI between callers and the implementation. Macros `DEFINE_PRINTKRB`, `_DEFINE_PRINTKRB`, `DESC_SV()`, `DESC_ID()`, `BLK0_LPOS()`, and `DESC0_ID()` encode layout/bootstrap semantics.

Dependencies: includes atomic/types/dev_printk headers; conditional fields in `struct printk_info` depend on `CONFIG_PRINTK_EXECUTION_CTX`. 32-bit sequence conversion helpers depend on `prb_first_seq()`.

Integration role: exposes the writer API (`prb_reserve*`, `prb_commit*`, `prb_record_text_space()`) and reader API (`prb_read_valid*`, `prb_first_valid_seq()`, iteration macros). Also defines static initialization path used by compile-time ringbuffer instances.

Risks: bootstrap semantics are non-obvious and critical. The “Hack #1/Hack #2” rules for initial sequence values and tail/head placement mean consumers must not reinterpret zero sequence or initial tail state naively. Special lpos values rely on alignment guarantees from `to_blk_size()`.

Study notes: read the “Descriptor Bootstrap” and overflow comments closely; they explain why initial IDs/lpos are intentionally near wrap boundaries. The header is not a thin declaration file; it contains core invariants needed to understand the `.c` implementation.

## `sources/bpf-next/kernel/printk/printk_ringbuffer_kunit_test.c`
Purpose: KUnit stress test for data integrity and race safety of the lockless printk ringbuffer under concurrent writers plus a validating reader.

Important symbols/configuration: module parameter `runtime_ms` controls duration. `struct prbtest_rbdata` is the embedded payload format; `prbtest_writer()` generates records with repeated per-CPU characters, and `prbtest_reader()` validates sequence monotonicity and payload consistency. `DEFINE_PRINTKRB(test_rb, 8, 5)` creates a private test ringbuffer.

Dependencies: KUnit resource/actions, kthreads, timers, CPU masks, wait queues, random helpers, and the printk ringbuffer API.

Integration role: exercises the ringbuffer independently of the global printk instance, with one reader CPU and one writer thread per remaining online CPU. Uses `prb_init()` reinitialization to make repeated test runs safe.

Risks: the test intentionally ignores reserve failures, so it validates integrity rather than throughput/availability. It checks payload shape and ordering but does not verify every state transition or line-count path. Single-CPU environments weaken the concurrency coverage.

Study notes: the payload is self-describing (`size` plus NUL-terminated repeated byte), which makes corruption easy to detect. The reader blocks on a waitqueue conditioned by `prb_read_valid()`, so it also exercises the public sequence-based read API rather than internals.

## `sources/bpf-next/kernel/printk/printk_safe.c`
Purpose: support safe/deferred printk behavior in contexts prone to console/printk deadlocks and track a “force console” mode.

Important symbols/configuration: global `force_con`, per-CPU `printk_context`, `printk_force_console_enter/exit()`, `__printk_safe_enter/exit()`, `__printk_deferred_enter/exit()`, `is_printk_force_console()`, `is_printk_legacy_deferred()`, and exported `vprintk()` wrapper.

Dependencies: per-CPU operations, NMI detection, migration control (`cant_migrate()`), KGDB/KDB hooks, and internal printk helpers like `force_legacy_kthread()` and `is_printk_cpu_sync_owner()`.

Integration role: provides state checks used by the printk subsystem to decide whether legacy/deferred printing paths are required, and routes `vprintk()` through KDB if active.

Risks: `printk_context` nesting must stay balanced across enter/exit pairs. Deferred enter/exit explicitly require migration-disabled context; misuse would break the per-CPU invariant. `force_con` is global and only counts, so callers must pair enters/exits carefully.

Study notes: this file is small but policy-heavy. The key decision point is `is_printk_legacy_deferred()`, which merges forced mode, safe-context nesting, NMI, and CPU-sync ownership into one predicate.

## `sources/bpf-next/kernel/printk/sysctl.c`
Purpose: registers `/proc/sys/kernel/*` sysctls related to printk behavior and access control.

Important symbols/configuration: `printk_sysctls[]` entries for `printk`, `printk_ratelimit`, `printk_ratelimit_burst`, `printk_delay`, `printk_devkmsg`, `dmesg_restrict`, and `kptr_restrict`. `proc_dointvec_minmax_sysadmin()` adds a `CAP_SYS_ADMIN` gate for sensitive toggles.

Dependencies: global printk tunables from elsewhere (`console_loglevel`, `printk_ratelimit_state`, `printk_delay_msec`, `devkmsg_log_str`, `dmesg_restrict`, `kptr_restrict`) plus generic sysctl handlers.

Integration role: bridges kernel printk globals into runtime sysctl configuration. `printk_sysctl_init()` installs the table under `kernel/`.

Risks: policy is split between generic sysctl bounds (`extra1/extra2`) and capability checks; changes here directly affect runtime observability and information exposure. `printk_devkmsg` delegates parsing to `devkmsg_sysctl_set_loglvl()`, so semantics depend on that external handler.

Study notes: this is mostly declarative. The main code-level behavior is the extra privilege gate for `dmesg_restrict` and `kptr_restrict`, not for the other printk knobs.

## `sources/bpf-next/kernel/profile.c`
Purpose: legacy kernel profiling support using a direct-mapped hit-count buffer indexed by PC range.

Important symbols/configuration: globals `prof_on`, `prof_shift`, `prof_len`, `prof_buffer`; boot parser `profile_setup()` (`__setup("profile=", ...)`); initialization via `profile_init()`; hit recording via `profile_hits()` and `profile_tick()`; `/proc/profile` handlers under `CONFIG_PROC_FS`.

Dependencies: text section bounds `_stext/_etext`, atomic counters, interrupt-register helpers, optional procfs, and architecture-specific `setup_profiling_timer()` weak hook.

Integration role: enables boot-time configured CPU/scheduler/KVM profiling and exports data through `/proc/profile` for tools like `readprofile`.

Risks: this is old-style low-level profiling, so buffer sizing depends on `prof_shift`; too-large shifts disable profiling. `/proc/profile` exposes raw binary layout and assumes userspace tooling understands it. `write_profile()` resets counters and may reprogram timers on SMP.

Study notes: the implementation is intentionally simple: shift PC into a bucket and atomically increment. The proc read path prepends `sample_step` before raw counter data, which is part of the on-disk ABI for readers.

## `sources/bpf-next/kernel/ptrace.c`
Purpose: machine-independent core of ptrace attach/detach, access checks, signal/syscall-stop handling, regset operations, and syscall entry points for native and compat ABIs.

Important symbols/configuration: `ptrace_access_vm()`, `__ptrace_link()/__ptrace_unlink()`, `ptrace_check_attach()`, `__ptrace_may_access()`, `ptrace_attach()`, `ptrace_detach()`, `ptrace_resume()`, `ptrace_request()`, `SYSCALL_DEFINE4(ptrace)`, and `COMPAT_SYSCALL_DEFINE4(ptrace)`. Helpers for `PTRACE_GET/SET_SYSCALL_INFO`, `PTRACE_PEEKSIGINFO`, regsets, sigmasks, and seccomp/rseq/user-dispatch requests are included under config guards.

Dependencies: task list locking, sighand locking, LSM hook `security_ptrace_access_check()`, namespace capability checks, MM access helpers, audit, seccomp, regset APIs, and architecture hooks (`arch_ptrace`, syscall_get/set helpers).

Integration role: central coordinator between userspace ptrace requests, common Linux task state transitions, and architecture-specific register/syscall mechanics. It also enforces parent/tracer relationships and freeze semantics around traced tasks.

Risks: highly concurrency-sensitive around task state, signal delivery, and credential changes. Access-control logic is layered and subtle, especially with dumpability, namespace capabilities, and `PTRACE_MODE_*CREDS`. `ptrace_resume()` and attach/detach flows must preserve wait/stop semantics exactly or debuggers/userspace can see broken stop states.

Study notes: separate the file mentally into four areas: access permission checks, tracer/tracee linkage and stop-state control, request dispatch, and syscall/regset helpers. `ptrace_check_attach()` plus `ptrace_freeze_traced()` are key to understanding why later request handlers can safely inspect mutable tracee state.

## `sources/bpf-next/kernel/range.c`
Purpose: utility operations for arrays of `struct range`: append, merge, subtract, clean/sort.

Important symbols/configuration: `add_range()`, `add_range_with_merge()`, `subtract_range()`, `clean_sort_range()`, `sort_range()`, and local comparator `cmp_range()`.

Dependencies: `linux/range.h`, `sort()`, `min/max`, `memmove()`, and `pr_err()` for slot exhaustion warnings.

Integration role: generic helper code for subsystems that manage address/extent ranges in fixed-size arrays, likely during early boot or resource setup.

Risks: semantics are half-open (`start >= end` treated as empty), and `subtract_range()` can silently fail to split when no free slot exists except for an error log. `add_range_with_merge()` does O(n) shifting and may reorder entries before a later sort.

Study notes: `clean_sort_range()` both compacts zeroed entries and sorts surviving ranges; callers that rely on slot positions should not assume stable ordering. The code does not coalesce adjacent-but-not-overlapping ranges unless the overlap test treats touching endpoints as common.

## `sources/bpf-next/kernel/rcu/Kconfig`
Purpose: build-time selection and tuning of RCU implementations and optional features.

Important symbols/configuration: core implementation choices `TREE_RCU`, `PREEMPT_RCU`, `TINY_RCU`, `TINY_SRCU`, `TREE_SRCU`; expert gate `RCU_EXPERT`; task-flavor options `TASKS_RCU`, `TASKS_RUDE_RCU`, `TASKS_TRACE_RCU`; topology/perf knobs `RCU_FANOUT`, `RCU_FANOUT_LEAF`; boosting/offload options `RCU_BOOST`, `RCU_NOCB_CPU`, `RCU_LAZY`, and related defaults.

Dependencies: many options derive from `SMP`, `PREEMPT*`, `HAVE_NMI`, `ARCH_HAS_NMI_SAFE_THIS_CPU_OPS`, `NO_HZ_FULL`, `PREEMPT_RT`, and `DEBUG`-adjacent config symbols.

Integration role: determines which source files under `kernel/rcu/` build and what runtime capabilities exist, including callback offload, lazy invocation, priority boosting, and task-based grace-period flavors.

Risks: several options are explicitly for testing/expert use and can significantly change performance, latency, or semantics. Defaults encode policy, for example `PREEMPT_RCU` on preemptible kernels and `TINY_RCU` only on non-SMP/non-preemptible systems.

Study notes: this file is important context for reading `Makefile`, `rcu.h`, and `rcuscale.c` because many code paths are compile-time eliminated. The help text documents intended workloads and tradeoffs more than strict implementation details.

## `sources/bpf-next/kernel/rcu/Kconfig.debug`
Purpose: debug/test configuration surface for RCU correctness, tracing, torture modules, stall reporting, and strict-grace-period experiments.

Important symbols/configuration: `PROVE_RCU`, `PROVE_RCU_LIST`, `RCU_SCALE_TEST`, `RCU_TORTURE_TEST`, `RCU_REF_SCALE_TEST`, stall controls (`RCU_CPU_STALL_TIMEOUT`, `RCU_EXP_CPU_STALL_TIMEOUT`, `RCU_CPU_STALL_CPUTIME`, `RCU_CPU_STALL_NOTIFIER`), tracing (`RCU_TRACE`), and experimental/test-only flags like `RCU_STRICT_GRACE_PERIOD`, `RCU_DYNTICKS_TORTURE`, and `TRIVIAL_PREEMPT_RCU`.

Dependencies: mainly `DEBUG_KERNEL`, `RCU_EXPERT`, `RCU_STALL_COMMON`, and selected torture infrastructure.

Integration role: gates compilation of the RCU scale/torture modules and additional debugging instrumentation referenced from `rcu.h` and test modules like `rcuscale.c`.

Risks: many options intentionally degrade performance or alter timing behavior to flush out bugs. `RCU_CPU_STALL_NOTIFIER` is explicitly described as dangerous because notifier bugs can suppress stall diagnostics.

Study notes: unlike the main Kconfig, this file is mostly about observability and stress tools. It explains why some code in `rcu.h` is stubbed or active only under debug/test configs.

## `sources/bpf-next/kernel/rcu/Makefile`
Purpose: build manifest for RCU implementation and test objects.

Important symbols/configuration: unconditional `obj-y += update.o sync.o`; conditional inclusion of `srcutree.o`, `srcutiny.o`, `rcutorture.o`, `rcuscale.o`, `refscale.o`, `tree.o`, `tiny.o`, and `rcu_segcblist.o`. `KCOV_INSTRUMENT := n` disables coverage instrumentation for this directory; `KCSAN` adds frame-pointer/debug flags.

Dependencies: directly keyed by Kconfig symbols such as `CONFIG_TREE_RCU`, `CONFIG_TINY_RCU`, `CONFIG_RCU_SCALE_TEST`, and `CONFIG_RCU_NEED_SEGCBLIST`.

Integration role: ties the Kconfig choices to concrete compiled objects. The segmented callback list implementation only builds when some RCU flavor requires it.

Risks: disabling KCOV is deliberate because coverage would be nondeterministic here; test infrastructure relying on KCOV should not expect signal from these files. `KCSAN` special flags imply concurrency debugging needs better unwindability in this directory.

Study notes: useful as a map of which implementation families exist and when `rcuscale.o` is present. It also shows that both core update/sync objects are always part of RCU regardless of flavor.

## `sources/bpf-next/kernel/rcu/rcu.h`
Purpose: shared internal RCU definitions spanning grace-period sequence arithmetic, debug helpers, stall/tracing hooks, topology helpers, and compile-time wrappers across RCU variants.

Important symbols/configuration: sequence helpers `rcu_seq_start()`, `rcu_seq_end()`, `rcu_seq_snap()`, `rcu_seq_done()`, `rcu_seq_diff()`, plus `RCU_GET_STATE_COMPLETED` and `RCU_SEQ_GP`. Debug/object helpers `debug_rcu_head_queue()` and `debug_rcu_head_unqueue()`. Tree-RCU geometry helpers, `raw_spin_*_rcu_node()` wrappers, and many config-specific stubs/prototypes.

Dependencies: tracepoints, slab/debug object support, many config gates (`CONFIG_TINY_RCU`, `CONFIG_RCU_STALL_COMMON`, `CONFIG_TASKS_RCU*`, `CONFIG_RCU_NOCB_CPU`, `CONFIG_TREE_RCU`, `CONFIG_TINY_SRCU`), and external globals/functions from the rest of the RCU subsystem.

Integration role: acts as the internal glue header that normalizes behavior across tree/tiny/tasks/srcu implementations and provides ordering-safe lock wrappers for `rcu_node` tree traversal.

Risks: sequence-counter helpers encode subtle state bits and ordering requirements; misuse can break grace-period detection. The custom `raw_spin_*_rcu_node()` wrappers exist specifically because ordinary unlock-then-lock across different nodes loses transitivity; bypassing them would introduce weak-memory bugs.

Study notes: this is mostly infrastructure and conditional API shaping, not a standalone algorithm. Focus first on the `rcu_seq_*` helpers and the `rcu_node` lock wrappers; they explain many ordering assumptions elsewhere.

## `sources/bpf-next/kernel/rcu/rcu_segcblist.c`
Purpose: implementation of segmented RCU callback lists, separating callbacks by readiness/grace-period stage while preserving counts and barrier safety.

Important symbols/configuration: simple-list helpers `rcu_cblist_*`; segmented-list operations `rcu_segcblist_init()`, `enqueue()`, `entrain()`, `extract_done_cbs()`, `extract_pend_cbs()`, `insert_*()`, `advance()`, `accelerate()`, and `merge()`. Length accounting uses either atomic or plain updates depending on `CONFIG_RCU_NOCB_CPU`.

Dependencies: `rcu_segcblist.h`, CPU hotplug locking for `merge()`, and heavy use of `READ_ONCE`/`WRITE_ONCE` plus explicit memory barriers.

Integration role: core queueing primitive for RCU callback management in tree/SRCU/tasks configurations that need segmented callback tracking (`CONFIG_RCU_NEED_SEGCBLIST`). It feeds callback invocation, grace-period waiting, offload, and `rcu_barrier()` correctness.

Risks: the `->len` field ordering is critical; the long comment on `rcu_segcblist_add_len()` explains why 0->1 and 1->0 transitions must be fully ordered relative to `rcu_barrier()`. Segment-tail pointer surgery in `advance()` and `accelerate()` is subtle and easy to break if segment invariants are not preserved.

Study notes: understand the segment model first: done, wait, next-ready, next. Then read `enqueue()`, `advance()`, and `accelerate()` together. `entrain()` is special-purpose for barrier-style callbacks, not normal GP assignment.

## `sources/bpf-next/kernel/rcu/rcu_segcblist.h`
Purpose: internal header exposing segmented callback list APIs plus small inline predicates/accessors.

Important symbols/configuration: `rcu_cblist_n_cbs()`, `rcu_segcblist_n_cbs()`, `rcu_segcblist_empty()`, `rcu_segcblist_is_enabled()`, `rcu_segcblist_is_offloaded()`, `rcu_segcblist_restempty()`, `rcu_segcblist_segempty()`, and the full function prototypes for list manipulation.

Dependencies: includes public `linux/rcu_segcblist.h`, so this file layers internal helpers on top of the shared type definitions and flags.

Integration role: gives the rest of RCU a lightweight way to query list state without open-coding pointer/flag logic, while hiding implementation in `rcu_segcblist.c`.

Risks: comments explicitly warn that `head == NULL` does not always mean “no callbacks exist” because invocation can temporarily detach groups; callers should often prefer `rcu_segcblist_n_cbs()`. Offloaded-state checks are config-sensitive.

Study notes: this header is mostly about invariants. The segment-emptiness helpers define how tail pointers encode segment boundaries, which is necessary to follow the `.c` algorithms.

## `sources/bpf-next/kernel/rcu/rcuscale.c`
Purpose: module-based scalability/performance test harness for multiple RCU flavors, plus optional `kfree_rcu()` stress tests.

Important symbols/configuration: module/torture params such as `gp_async`, `gp_exp`, `holdoff`, `minruntime`, `nreaders`, `nwriters`, `shutdown_secs`, `writer_holdoff*`, `kfree_rcu_test*`. The `struct rcu_scale_ops` vtable abstracts flavors (`rcu`, `srcu`, `srcud`, optional tasks variants). Main workers are `rcu_scale_reader()` and `rcu_scale_writer()`, with init/cleanup via `rcu_scale_init()`/`rcu_scale_cleanup()`.

Dependencies: torture framework, RCU/SRCU APIs, optional task-RCU APIs from `rcu.h`, kthreads, scheduler controls, per-CPU affinity, linked lists for async-GP freelists, and optional lazy-RCU helpers.

Integration role: built only with `CONFIG_RCU_SCALE_TEST`; used to benchmark grace-period throughput/latency and stress async/expedited paths. The kfree mode separately measures RCU-backed deferred frees and optionally validates lazy callback timing.

Risks: intentionally intrusive test code: can force poweroff on completion, pins threads to CPUs, elevates writer scheduling priority, and assumes torture environment semantics. Async GP mode depends on `gp_async_max` freelist accounting; failures here skew measurements or stall completion. Some flavor ops are optional, so unsupported combinations degrade or warn rather than providing exact semantics.

Study notes: the ops table is the key abstraction; once understood, most of the file is generic harness logic. Separate the normal GP writer benchmark path from the `kfree_rcu_test` path, which has different metrics and its own self-test for lazy callbacks.
