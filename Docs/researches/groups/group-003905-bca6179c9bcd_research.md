## `sources/bpf-next/kernel/bpf/rqspinlock.c`

Implements a resilient queued spinlock for BPF-facing use, layering timeout/deadlock detection on top of qspinlock/MCS-style queuing and exposing it as BPF kfuncs. Core state is per-CPU `rqspinlock_held_locks` plus `struct rqspinlock_timeout`, which drive AA self-deadlock detection (`check_deadlock_AA`), limited ABBA detection across CPUs (`check_deadlock_ABBA`), and timeout enforcement (`check_timeout`, `RES_*` macros).

Important lock paths are `resilient_tas_spin_lock()` as the fallback when `CONFIG_QUEUED_SPINLOCKS` is absent, and `resilient_queued_spin_lock_slowpath()` when qspinlock support exists. The slow path reuses kernel qspinlock mechanics (`queued_fetch_set_pending_acquire`, `xchg_tail`, `grab_mcs_node`, `arch_mcs_spin_lock_contended`, `set_locked`) but adds bounded waits, queue teardown on timeout via `try_cmpxchg_tail()`, and special handling for deadlock errors versus timeout errors. The code is heavily configuration-dependent: `CONFIG_QUEUED_SPINLOCKS` gates the queueing implementation, `res_smp_cond_load_acquire` can alter timeout amortization behavior, and the implementation assumes subword atomics are available.

BPF integration is at the end of the file: `bpf_res_spin_lock`, `bpf_res_spin_unlock`, and irqsave/irqrestore variants wrap `res_spin_lock`/`res_spin_unlock`, disable preemption, manage IRQ state when needed, and report failures through `bpf_prog_report_rqspinlock_violation()` using the stream subsystem. `BTF_KFUNCS_START` registers these as kfuncs for `BPF_PROG_TYPE_UNSPEC`, so this file is both synchronization code and BPF ABI surface.

Main risks visible here are concurrency subtlety and partial deadlock coverage. ABBA detection is explicitly non-exhaustive and races against changing remote per-CPU lock tables; timeout-based recovery is the last line of defense. Queue teardown on timeout/deadlock is delicate because it manipulates shared qspinlock state while preserving lock validity. Study notes: trace the three phases separately: pending-bit optimistic spinning, MCS queue wait, and BPF wrapper/error-report path.

## `sources/bpf-next/kernel/bpf/rqspinlock.h`

This header contributes a single helper, `try_cmpxchg_tail()`, for atomically replacing only the qspinlock tail field while preserving the current locked/pending bits. It reads `lock->val`, checks whether `_Q_TAIL_MASK` still matches the expected `tail`, synthesizes a new word from `(old & _Q_LOCKED_PENDING_MASK) | new_tail`, and retries with `atomic_try_cmpxchg_relaxed()`.

Dependencies are explicit: it includes `../locking/qspinlock.h` and relies on qspinlock bit layout macros like `_Q_TAIL_MASK` and `_Q_LOCKED_PENDING_MASK`. Its integration role is narrow but important: `rqspinlock.c` uses it during timeout recovery to collapse a wait queue head back to an empty tail without trampling concurrent lock/pending-bit updates.

Main risk is correctness under concurrent mutation of the full lock word; the helper intentionally uses relaxed ordering and depends on prior publication ordering from the queue node initialization path. Study note: read this together with the timeout path in `resilient_queued_spin_lock_slowpath()` because the header only makes sense in that recovery protocol.

## `sources/bpf-next/kernel/bpf/stackmap.c`

Implements the BPF stack trace map type and stack-collection helpers used by BPF programs. The map stores deduplicated stack traces in hash buckets backed by preallocated `struct stack_map_bucket` objects from a per-CPU freelist; `struct bpf_stack_map` ties together generic `bpf_map`, bucket array, element arena, and freelist.

Key allocation/configuration logic lives in `stack_map_alloc()`: it validates `map_flags` against `STACK_CREATE_FLAG_MASK`, enforces `key_size == 4`, value-size alignment, and `sysctl_perf_event_max_stack` limits, rounds `max_entries` up to a power-of-two bucket count, allocates callchain buffers with `get_callchain_buffers()`, and preallocates element storage via `prealloc_elems_and_freelist()`. `stack_map_use_build_id()` and `stack_map_data_size()` switch between raw `u64` IP stacks and `struct bpf_stack_build_id` payloads.

Stack acquisition and deduplication center on `__bpf_get_stackid()` and `__bpf_get_stack()`. `__bpf_get_stackid()` hashes the post-skip frames, optionally resolves build IDs with `stack_map_get_build_id_offset()`, compares against an existing bucket, and either returns an existing ID, rejects collisions unless `BPF_F_REUSE_STACKID` is set, or installs a new bucket with `xchg`. Helper entry points include `bpf_get_stackid`, `bpf_get_stackid_pe`, `bpf_get_stack`, `bpf_get_stack_sleepable`, `bpf_get_task_stack`, `bpf_get_task_stack_sleepable`, and `bpf_get_stack_pe`, which vary by context source and whether faults are allowed.

Dependencies are broad: perf callchains, stacktrace helpers, build ID parsing, VMAs and `mmap_read_trylock`, per-CPU freelists, and BPF map infrastructure. Integration role is dual: it defines `stack_trace_map_ops` for map syscalls/program access, and it provides helper implementations that populate those maps or raw user buffers.

Risks visible here are collision/overwrite behavior and context sensitivity. Non-build-id mode compares only raw IP arrays; build-id mode may fall back per-frame or globally to raw IP reporting when `mmap` locking or build-ID lookup fails. Bucket replacement uses a single bucket per hash slot, so collisions are handled by reuse-or-error rather than chaining. Study notes: separate the map lifecycle (`alloc/free/extract/delete`) from stack helper semantics, and pay attention to the sleepable vs non-sleepable `may_fault` split.

## `sources/bpf-next/kernel/bpf/states.c`

This file implements verifier state pruning, equivalence checking, SCC-aware backedge handling, and related memory-management heuristics. It is central to verifier complexity control: `bpf_is_state_visited()` decides whether the current state can be pruned, whether an infinite loop is detected, and when a new checkpointed state should be stored.

Important subsystems are:
- State lifetime/accounting: `update_peak_states()`, `state_parent_as_list()`, `maybe_free_verifier_state()`, `bpf_update_branch_counts()`.
- SCC/backedge tracking: `compute_scc_callchain()`, `scc_visit_lookup()`, `scc_visit_alloc()`, `maybe_enter_scc()`, `maybe_exit_scc()`, `add_scc_backedge()`, `propagate_backedges()`, `incomplete_read_marks()`.
- State normalization and comparison: `clean_verifier_state()`, `__clean_func_state()`, `regsafe()`, `stacksafe()`, `stack_arg_safe()`, `refsafe()`, `states_equal()`, plus ID-mapping helpers `check_ids()` and `check_scalar_ids()`.

`regsafe()` is the core semantic comparator: it enforces exact type equality, handles scalar range/tnum subset reasoning, preserves ID/ref-object relationships via `bpf_idmap`, and has special cases for packet pointers, stack pointers, arena pointers, dynptr/iterator/IRQ stack slots, and exact-vs-range comparisons. `stacksafe()` mirrors that logic for spilled register state and stack slot typing, including handling of half-slot liveness and pseudo-unbound scalars via `unbound_reg`. `states_equal()` composes register, stack, stack-arg, ref-state, frame, speculative, and callsite checks.

Integration role is deep inside verifier control flow. `bpf_is_state_visited()` traverses explored states at an instruction index, applies special logic for iterators (`is_iter_next_insn`, `iter_active_depths_differ`), `may_goto`, callbacks, SCC-incomplete states, and pruning heuristics (`miss_cnt`, `hit_cnt`, free-list eviction). It also creates preserved verifier-state snapshots for later reuse.

Main risks are correctness bugs in equivalence rules and convergence logic. A false-positive equality can unsafely prune verification; a false-negative increases verifier cost. The SCC machinery exists specifically because liveness/precision marks are incomplete inside loops, so pruning behavior depends on careful delayed propagation. Study notes: read `bpf_is_state_visited()` alongside the helper comparators; the file’s main value is how those pieces are orchestrated, not any single comparator in isolation.

## `sources/bpf-next/kernel/bpf/stream.c`

Provides a per-program streaming/logging facility for BPF programs, with kernel-side buffering, staged formatting, readout to userspace, and BPF kfunc entry points. The data model is `struct bpf_stream_elem` nodes stored first in a lockless `llist` log, then exposed through a mutex-protected backlog for ordered consumption.

Core mechanics:
- Allocation/push: `bpf_stream_elem_alloc()`, `__bpf_stream_push_str()`, `bpf_stream_push_str()`.
- Capacity control: `bpf_stream_consume_capacity()` and `bpf_stream_release_capacity()` enforce `BPF_STREAM_MAX_CAPACITY` using an atomic byte counter.
- Ordered reading: `bpf_stream_backlog_fill()` drains and reverses the `llist`, and `bpf_stream_read()` copies partial or full elements to userspace while tracking `consumed_len`.
- Lifecycle: `bpf_prog_stream_init()` initializes both stdout/stderr streams in `prog->aux`, and `bpf_prog_stream_free()` frees pending log and backlog elements.

BPF-facing interfaces are `bpf_stream_vprintk()` and `bpf_stream_print_stack()`. `bpf_stream_vprintk()` validates the stream ID and argument blob, uses `bpf_bprintf_prepare()`/`bstr_printf()` to format into bounded buffers, and appends the result to the target stream. `bpf_stream_print_stack()` uses staged logging (`bpf_stream_stage`) plus `bpf_stream_dump_stack()` to emit a formatted stack trace. The staging API (`bpf_stream_stage_init`, `bpf_stream_stage_printk`, `bpf_stream_stage_commit`, `bpf_stream_stage_free`) batches multiple fragments and charges capacity only once at commit time.

Dependencies include BPF formatting buffers, `kmalloc_nolock`/`kfree_nolock`, linked-list primitives, mutexes, userspace copy helpers, and BPF symbol/line lookup (`bpf_prog_ksym_find`, `bpf_prog_get_file_line`) during stack dumps. Integration role is as a debugging/reporting transport; `rqspinlock.c` visibly depends on it for lock-violation diagnostics.

Risks are capacity accounting and partial-consume behavior. `bpf_stream_push_str()` reserves capacity before insertion, so failures after reservation would matter; here the lower-level push only fails on allocation and returns immediately, so review capacity leak scenarios carefully. The code also relies on the mutex/backlog split to preserve read order while accepting lockless producers. Study notes: track the difference between direct stream writes and staged writes; the latter is the safer path for multi-line atomic diagnostics.
