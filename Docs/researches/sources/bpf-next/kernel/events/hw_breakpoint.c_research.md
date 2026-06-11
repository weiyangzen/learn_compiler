# Research: sources/bpf-next/kernel/events/hw_breakpoint.c

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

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
