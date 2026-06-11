# Research: sources/bpf-next/kernel/entry/common.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/entry/common.c`
- Purpose: generic IRQ/NMI entry/exit and exit-to-user-mode work handling for architectures using common entry code.
- Important symbols/config: `exit_to_user_mode_loop()`, `irqentry_enter()`, `irqentry_exit()`, NMI helpers, weak `arch_do_signal_or_restart()`; `EXIT_TO_USER_MODE_WORK_LOOP` and `TIF_SLICE_EXT_*` macros vary with `CONFIG_HAVE_GENERIC_TIF_BITS` and `CONFIG_PREEMPT_RT`.
- Dependencies/integration: consumes thread-info flags, scheduler, rseq helpers, uprobes, livepatch, user-mode resume work, RCU/lockdep/ftrace/KMSAN instrumentation boundaries, and optional preempt-dynamic static call/key plumbing.
- Risks/study notes: correctness depends on exact interrupt enable/disable sequencing in the user-exit loop; NMI paths are marked `noinstr` and explicitly bracket tracing/sanitizer interactions; architecture hooks can extend behavior at both user-exit and IRQ-exit reschedule points.
