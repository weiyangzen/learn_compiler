## `sources/bpf-next/kernel/events/hw_breakpoint.c`
Purpose: arch-independent hardware-breakpoint slot accounting and perf PMU glue. It tracks breakpoint capacity across CPUs and tasks, validates new requests, and wires breakpoint events into perf.

Important symbols/configuration:
- `struct bp_slots_histogram`, `struct bp_cpuinfo`: core accounting state for pinned slots per CPU and per task.
- `bp_cpuinfo_sem`: per-CPU rwsem governing snapshot-vs-update rules; readers may update atomic task histograms, writers are required for stable global reads.
- `task_bps_ht`: `rhltable` keyed by `hw_perf_event.target`, used to enumerate task-attached breakpoints.
- `hw_breakpoint_slots_cached()`, `init_breakpoint_slots()`: support either compile-time constant slot counts via `hw_breakpoint_slots` or runtime-probed slot counts.
- `toggle_bp_slot()`, `max_bp_pinned_slots()`, `task_bp_pinned()`: constraint engine for CPU-pinned vs task-pinned vs all-CPU task breakpoints.
- `perf_breakpoint` PMU and `init_hw_breakpoint()`: register perf callbacks and the die notifier.

Dependencies/integration:
- Depends on perf (`struct perf_event`, `perf_event_create_kernel_counter`, PMU callbacks), arch hooks (`hw_breakpoint_arch_parse`, `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `arch_check_bp_in_kernelspace`), CPU masks, percpu state, and rhashtable/RCU.
- `register_perf_hw_breakpoint()` reserves a slot before parsing/installing the arch breakpoint, and `bp_perf_event_destroy()` releases it during event teardown.
- Exports user/kernel helper APIs such as `register_user_hw_breakpoint()`, `modify_user_hw_breakpoint()`, `register_wide_hw_breakpoint()`.

Risks:
- Concurrency is subtle: correctness depends on the mixed mutex/percpu-rwsem/atomic protocol described in comments. Misusing lock mode around histogram reads would corrupt slot accounting.
- `__modify_bp_slot()` temporarily releases old capacity before reserving new; failure paths try to restore old state and warn if that restoration fails.
- `dbg_reserve_bp_slot()`/`dbg_release_bp_slot()` intentionally bypass normal locking and suppress lockdep assertions, so they rely on debugger-side discipline.
- `hw_breakpoint_is_used()` assumes histogram consistency; hitting the global `cpu_pinned` warning implies internal accounting drift.

Study notes:
- The most important logic is the three-case transition handling in `toggle_bp_slot()` when task breakpoints move between CPU-independent and CPU-dependent accounting.
- `find_slot_idx()` collapses breakpoint types into instruction vs data slot classes, so capacity is tracked per class rather than per exact access mode.
- Kernel-space breakpoints require `CAP_SYS_ADMIN` unless excluded by parse failure, preventing trap-recursion abuse from unprivileged users.

## `sources/bpf-next/kernel/events/hw_breakpoint_test.c`
Purpose: KUnit coverage for the slot-accounting logic in `hw_breakpoint.c`, especially CPU/task scoping transitions that are easy to regress.

Important symbols/configuration:
- `TEST_REQUIRES_BP_SLOTS()` skips cases when hardware exposes too few data breakpoint slots.
- `register_test_bp()` creates kernel perf counters with `HW_BREAKPOINT_RW`, address taken from `break_vars[idx]`.
- `fill_bp_slots()` and `fill_one_bp_slot()` build controlled occupancy scenarios.
- Test cases cover one CPU, many CPUs, one task/all CPUs, one task/one CPU, mixed scoping, two-task interactions, and transitions between all-CPU and single-CPU task breakpoints.

Dependencies/integration:
- Uses KUnit, perf breakpoint creation helpers, `hw_breakpoint_slots(TYPE_DATA)`, `hw_breakpoint_is_used()`, and `unregister_hw_breakpoint()`.
- Creates a dummy second task with `kthread_create()` to exercise per-task independence.

Risks:
- Tests assume the system is otherwise not using breakpoints; `test_init()` skips when `hw_breakpoint_is_used()` is already true.
- Many cases require at least two online CPUs and enough hardware slots, so coverage is environment-dependent.
- The global `test_bps[]` array and `__other_task` state make cleanup correctness important; `test_exit()` explicitly drains all registrations and validates no residual slot use.

Study notes:
- The most valuable cases are the “mixed” and transition tests, because they stress the global-vs-per-CPU histogram rebalancing paths in `toggle_bp_slot()`.
- `TEST_EXPECT_NOSPC()` makes the intended contract explicit: once accounted capacity is full, new registrations must fail with `-ENOSPC`, not a generic error.

## `sources/bpf-next/kernel/events/internal.h`
Purpose: internal perf-events header for ring-buffer/AUX-buffer management, copy helpers, recursion tracking, and architecture feature shims.

Important symbols/configuration:
- `struct perf_buffer`: combined metadata for main perf ring buffer and AUX area, with refcounts, mmap bookkeeping, wakeup thresholds, and page arrays.
- `rb_toggle_paused()`, `rb_has_aux()`, `perf_data_size()`, `perf_aux_size()`: small state/size helpers used by ring-buffer code.
- `DEFINE_OUTPUT_COPY` macro family: generates fast page-wrapping copy helpers (`__output_copy`, `__output_skip`, `__output_copy_user`).
- `get_recursion_context()` / `put_recursion_context()`: per-interrupt-context recursion guard using `interrupt_context_level()`.
- `arch_perf_have_user_stack_dump()` and `perf_user_stack_pointer()` abstract optional user-stack-dump support.

Dependencies/integration:
- Included by perf event internals; `ring_buffer.c` depends heavily on the `perf_buffer` layout and copy macros.
- Bridges generic code with arch hooks such as `arch_perf_out_copy_user` and config options like `CONFIG_PERF_USE_VMALLOC` and `CONFIG_HAVE_PERF_USER_STACK_DUMP`.

Risks:
- The output-copy macros are dense and rely on caller-maintained `perf_output_handle` invariants; page advancement bugs here would corrupt perf records.
- `rb_toggle_paused()` treats “no data pages” as implicitly paused, which is a correctness condition for callers that only check `rb->paused`.
- `get_recursion_context()` assumes `recursion[]` is sized for all interrupt contexts.

Study notes:
- This header is more about performance and invariants than policy; the copy macros and `perf_buffer` field semantics are the key pieces to understand before reading `ring_buffer.c`.
- The AUX fields are not an addon struct; they are embedded into the same `perf_buffer`, so main-buffer and AUX lifetimes are coupled by refcount rules.

## `sources/bpf-next/kernel/events/ring_buffer.c`
Purpose: implementation of perf event ring buffers and AUX buffers, including record reservation/publication, wakeups, buffer allocation, and mmap page lookup.

Important symbols/configuration:
- `perf_output_get_handle()` / `perf_output_put_handle()`: manage nested writers and publish `data_head` only for the outermost writer.
- `__perf_output_begin()`: reserves space, handles paused buffers, lost-event synthesis, forward/backward writing, and watermark updates.
- `perf_aux_output_begin()` / `perf_aux_output_end()`: AUX producer API for PMU drivers, with separate nesting/refcounting and overwrite-vs-non-overwrite behavior.
- `rb_alloc_aux()` / `rb_free_aux()`: AUX page allocation and PMU-specific `setup_aux` / `free_aux` integration.
- `rb_alloc()` / `rb_free()`: main ring-buffer allocation, with separate non-`vmalloc` and `CONFIG_PERF_USE_VMALLOC` implementations.
- `perf_mmap_to_page()`: maps user-visible offsets into main or AUX backing pages, with bounds checks and `array_index_nospec()` on AUX indexing.

Dependencies/integration:
- Consumes `struct perf_buffer` and macros from `internal.h`.
- Integrates with perf events (`event->rb`, `pending_irq`, `lost_samples`, sample-id helpers) and PMU callbacks (`setup_aux`, `free_aux`, capability flags).
- Relies on RCU for `event->rb` lifetime in main output paths, but uses explicit buffer refcounts for AUX because AUX transactions may span PMU add/del windows.

Risks:
- Memory ordering is critical; comments explicitly pair kernel barriers with userspace head/tail synchronization. Any change to reservation/publication ordering is high risk.
- Nested writer handling is intentionally NMI-safe but subtle; stale head publication is avoided by retry logic in `perf_output_put_handle()`.
- AUX lifetime rules are easy to violate: `aux_mmap_count`, `aux_refcount`, and `aux_nest` prevent freeing pages while in-atomic producers still use them.
- In overwrite AUX mode with `PERF_PMU_CAP_AUX_NO_SG`, allocation must end up as one contiguous chunk; otherwise setup fails.

Study notes:
- Read `__perf_output_begin()` together with `perf_output_put_handle()`; they are a matched protocol for reservation, visibility, and wakeups.
- The file has two distinct data paths: normal perf samples into `data_pages[]`, and PMU-owned raw traces into AUX pages. Their synchronization models overlap but are not identical.

## `sources/bpf-next/kernel/events/uprobes.c`
Purpose: core user-space probe implementation. It manages probe registration by inode/offset, breakpoint insertion/removal in mapped user pages, execute-out-of-line (XOL) single-step handling, and uretprobe return tracking.

Important symbols/configuration:
- `struct uprobe`: tree node keyed by `(inode, offset)`, consumer lists, refcounting, and arch-owned instruction/XOL state.
- Global structures: `uprobes_tree`, `uprobes_treelock` + `uprobes_seqcount`, `dup_mmap_sem`, `uretprobes_srcu`, delayed ref-counter list/mutex.
- Breakpoint patching pipeline: `prepare_uprobe()`, `set_swbp()`, `set_orig_insn()`, `uprobe_write()`, `__uprobe_write()`.
- Registration lifecycle: `alloc_uprobe()`, `insert_uprobe()`, `consumer_add()/consumer_del()`, `uprobe_register()`, `uprobe_unregister_nosync()`, `uprobe_apply()`.
- MM/VMA integration: `build_map_info()`, `register_for_each_vma()`, `uprobe_mmap()`, `uprobe_munmap()`, delayed ref-counter support.
- XOL and runtime handling: `get_xol_area()`, `xol_get_insn_slot()`, `pre_ssout()`, `handle_swbp()`, `handle_singlestep()`, `uprobe_notify_resume()`.
- Uretprobe state: `struct return_instance`, `hprobe_*` state machine, `prepare_uretprobe()`, `uprobe_handle_trampoline()`, `ri_timer()`.

Dependencies/integration:
- Heavily tied to MM internals: VMAs, folios, GUP, MMU notifiers, THP collapse, page tables, `mm_flags_*`.
- Uses arch hooks for instruction analysis, trap encoding, single-step preparation/cleanup, trampoline handling, and XOL copying.
- Hooks into task lifecycle via `utask`, fork/dup paths (`uprobe_copy_process`, `uprobe_dup_mmap`), and die notifier registration in `uprobes_init()`.

Risks:
- Concurrency and lifetime management are exceptionally complex: probes are protected by a mix of refcounting, RCU tasks trace, SRCU, rwsems, seqcount, and mm locks.
- `uprobe_write()` intentionally mutates anonymous COW-broken user pages under page-table lock after MMU notifier invalidation; this is correctness-sensitive and MM-dependent.
- Return-probe handling must survive fork, longjmp/tail-call-like stack changes, and consumer removal races; the `hprobe` leased/stable/gone state machine exists to prevent UAF.
- Delayed reference-counter updates mean correctness can depend on later `mmap` activity for SDT-style reference counters.

Study notes:
- Conceptually split the file into four subsystems: registration tree, breakpoint page patching, XOL/singlestep runtime, and uretprobe return-stack tracking.
- The registration fast lookup path is `find_active_uprobe_speculative()` plus seqcount validation; this is a lockless optimization over the RB tree and current mm state.
- Many helpers are `__weak`, signaling arch override points rather than optional behavior within this file.

## `sources/bpf-next/kernel/exec_domain.c`
Purpose: minimal execution-domain/personality support in this tree slice.

Important symbols/configuration:
- `execdomains_proc_show()` exposes a fixed `/proc/execdomains` entry that reports only the native Linux domain.
- `SYSCALL_DEFINE1(personality, ...)` returns the old `current->personality` and, unless passed `0xffffffff`, applies `set_personality()`.

Dependencies/integration:
- Depends on procfs only when `CONFIG_PROC_FS` is enabled.
- Hooks via `module_init(proc_execdomains_init)` and the `personality` syscall entrypoint.

Risks:
- This implementation is intentionally thin; all real personality semantics live elsewhere (`set_personality()` and ABI-specific consumers).
- `/proc/execdomains` is informational and hardcoded here, so it does not enumerate dynamic or historical domain structures.

Study notes:
- The file shows that modern personality handling is no longer centered on a rich exec-domain registry here; this code mostly preserves the syscall/API surface.

## `sources/bpf-next/kernel/exit.c`
Purpose: process and thread exit, parent notification, reparenting, wait-family syscalls, and related bookkeeping for task teardown.

Important symbols/configuration:
- Exit controls: `oops_limit`, `oops_count`, sysctl/sysfs exposure.
- Teardown core: `do_exit()`, `release_task()`, `__exit_signal()`, `exit_mm()`, `exit_notify()`, `make_task_dead()`, `do_group_exit()`.
- Reparenting/orphan logic: `find_child_reaper()`, `find_new_reaper()`, `forget_original_parent()`, `kill_orphaned_pgrp()`.
- Wait implementation: `wait_task_zombie()`, `wait_task_stopped()`, `wait_task_continued()`, `wait_consider_task()`, `__do_wait()`, `do_wait()`, `kernel_waitid()`, `kernel_wait4()`.
- Task lifetime tail: `delayed_put_task_struct()`, `put_task_struct_rcu_user()`.

Dependencies/integration:
- Central scheduler/MM/signal/fs/cgroup/perf integration point during task death.
- Explicit hooks into `perf_event_exit_task()` and `flush_ptrace_hw_breakpoint(tsk)`, tying this file to the perf and hardware-breakpoint code in this work item.
- Exposes syscall implementations for `exit`, `exit_group`, `wait4`, `waitid`, compat variants, and optional `waitpid`.

Risks:
- Ordering is critical: `perf_event_exit_task()` happens before `exit_mm()` because sampling may still dereference `->mm`.
- Parent notification and zombie reaping are lock-sensitive and intentionally interleave with `tasklist_lock`, sighand locks, and RCU.
- `make_task_dead()` is the catastrophic fallback path after oopses; it has to repair IRQ/preempt state well enough to reach `do_exit()` or panic.
- Wait semantics are intricate around ptrace, clone children, zombie thread-group leaders, and `WNOWAIT`/`WCONTINUED` interactions.

Study notes:
- `do_exit()` is best read as a carefully ordered teardown pipeline: mark exiting, stop observability hooks, tear down mm/resources, notify/reap relationships, then hand final death to scheduler/RCU.
- The wait side is almost a separate subsystem embedded in the same file; `wait_consider_task()` is the main policy combiner for zombie/stopped/continued states.

## `sources/bpf-next/kernel/exit.h`
Purpose: local declarations for the wait/exit code.

Important symbols/configuration:
- `struct waitid_info`: compact kernel-side result carrier for `waitid`.
- `struct wait_opts`: shared state for wait operations, including target selector, output buffers, waitqueue entry, and transient error/status fields.
- Declares `pid_child_should_wake()`, `__do_wait()`, and `kernel_waitid_prepare()`.

Dependencies/integration:
- Included by `exit.c`; it defines the internal contract between syscall/front-end setup and the shared wait engine.

Risks:
- Minimal header, but `wait_opts` field semantics are subtle because callers rely on `notask_error`, `wo_stat`, and the embedded waitqueue entry being initialized exactly right.

Study notes:
- Useful as a map before reading the wait logic in `exit.c`; it shows the internal state threaded through the various wait helpers.

## `sources/bpf-next/kernel/extable.c`
Purpose: exception-table management and kernel-text address classification helpers.

Important symbols/configuration:
- `text_mutex`: global serialization for text patching and related modifications.
- `main_extable_sort_needed`, `sort_main_extable()`: boot-time sorting of built-in exception table if build tooling did not pre-sort it.
- `search_kernel_exception_table()` and `search_exception_tables()`: lookup across core kernel, modules, and BPF exception tables.
- `core_kernel_text()`, `kernel_text_address()`, `__kernel_text_address()`: classify addresses as executable kernel text, including init text and dynamic code areas.
- Function-descriptor helpers under `CONFIG_HAVE_FUNCTION_DESCRIPTORS`.

Dependencies/integration:
- Ties together extable helpers, module/BPF exception tables, ftrace trampolines, kprobe slots, and RCU/watch-state handling.
- `kernel_text_address()` temporarily enters an NMI-like RCU state when RCU is not watching, because module/BPF/kprobe text queries require RCU protection.

Risks:
- Text classification is broader than core `.text`; mistakes here affect stack unwinding, symbolization, and safety checks around patchable code.
- The RCU-not-watching path is delicate; it compensates for contexts like idle/offline transitions where stack dumps can still occur.

Study notes:
- `search_exception_tables()` is small but important: BPF exception tables are first-class citizens alongside kernel and module extables in this tree.
- The distinction between `core_kernel_text()` and `kernel_text_address()` matters: the latter includes dynamic executable regions outside built-in core text.

## `sources/bpf-next/kernel/fail_function.c`
Purpose: debugfs-driven function-level fault injection using kprobes to override function return values at selected injectable symbols.

Important symbols/configuration:
- `struct fei_attr`: one injected function entry, storing the `kprobe`, configured return value, and list linkage.
- `fei_fault_attr`: shared fault-injection policy state used by `should_fail()`.
- `adjust_error_retval()`: validates/coerces configured return values against the target function’s injectable error type.
- `fei_kprobe_handler()`: pre-handler that overrides execution with an immediate return when failure injection triggers.
- Debugfs interface: `fail_function/inject` for add/remove/list management and per-symbol `retval` files.

Dependencies/integration:
- Depends on `error-injection.h` metadata (`within_error_injection_list()`, `get_injectable_error_type()`), kallsyms name lookup, kprobes, and debugfs.
- Uses a dummy post-handler to disable kprobe jump optimization because optimized probes cannot support execution-path override.

Risks:
- Only symbols marked injectable are allowed; otherwise writes fail with `-ERANGE`, which protects arbitrary function hijacking.
- `retval` writes can race with attribute removal, so getters/setters revalidate membership in `fei_attr_list` under `fei_lock`.
- Symbol selection is by current kallsyms name; module unload/reload or symbol changes outside this file could affect operational expectations.

Study notes:
- The user interface is intentionally simple: write a symbol name to add, `!symbol` to remove one, blank/whitespace to remove all.
- The core behavior is “return early with a synthetic value,” not arbitrary fault scripting; type-aware validation is the main safety mechanism visible here.
