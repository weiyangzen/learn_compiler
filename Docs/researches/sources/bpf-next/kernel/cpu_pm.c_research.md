# Research: sources/bpf-next/kernel/cpu_pm.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/cpu_pm.c`
Purpose: raw-notifier-based CPU and CPU-cluster power-management notifications, including suspend/resume syscore integration.

Important symbols/configuration:
- `cpu_pm_notifier` wraps a `raw_notifier_head` plus a `raw_spinlock_t` to stay safe in idle/RT-sensitive contexts.
- Entry points: `cpu_pm_enter/exit()` and `cpu_cluster_pm_enter/exit()`.
- `CONFIG_PM` registers a `syscore` object that emits CPU/cluster PM notifications on suspend/resume.

Dependencies/integration:
- Uses raw notifier chains, RCU read-side protection for non-robust notifications, and robust notifier calls for entry paths that need rollback events.
- Intended for low-level state save/restore users such as timers, interrupt controller state, or CPU-local coprocessor context.

Risks:
- Callers must have interrupts disabled and maintain strict pairing.
- Robust enter/failed-enter semantics mean notifier implementations must tolerate partial progress.

Study notes:
- The distinction between `cpu_pm_notify()` and `cpu_pm_notify_robust()` is the key design detail.
