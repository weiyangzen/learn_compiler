# Research: sources/bpf-next/kernel/printk/printk_safe.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/printk/printk_safe.c`
Purpose: support safe/deferred printk behavior in contexts prone to console/printk deadlocks and track a “force console” mode.

Important symbols/configuration: global `force_con`, per-CPU `printk_context`, `printk_force_console_enter/exit()`, `__printk_safe_enter/exit()`, `__printk_deferred_enter/exit()`, `is_printk_force_console()`, `is_printk_legacy_deferred()`, and exported `vprintk()` wrapper.

Dependencies: per-CPU operations, NMI detection, migration control (`cant_migrate()`), KGDB/KDB hooks, and internal printk helpers like `force_legacy_kthread()` and `is_printk_cpu_sync_owner()`.

Integration role: provides state checks used by the printk subsystem to decide whether legacy/deferred printing paths are required, and routes `vprintk()` through KDB if active.

Risks: `printk_context` nesting must stay balanced across enter/exit pairs. Deferred enter/exit explicitly require migration-disabled context; misuse would break the per-CPU invariant. `force_con` is global and only counts, so callers must pair enters/exits carefully.

Study notes: this file is small but policy-heavy. The key decision point is `is_printk_legacy_deferred()`, which merges forced mode, safe-context nesting, NMI, and CPU-sync ownership into one predicate.
