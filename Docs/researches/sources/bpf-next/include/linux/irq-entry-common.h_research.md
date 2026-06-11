# Research: sources/bpf-next/include/linux/irq-entry-common.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irq-entry-common.h`
Purpose: shared entry/exit machinery for syscall and interrupt transitions, especially lockdep, tracing, RCU/context tracking, rseq, and deferred hrtimer rearm. Important symbols: `EXIT_TO_USER_MODE_WORK*` masks, `enter_from_user_mode()`, `exit_to_user_mode*()` helpers, `irqentry_enter_from_{user,kernel}_mode()`, `irqentry_exit_to_{user,kernel}_mode()`, opaque `irqentry_state_t`, and top-level `irqentry_enter()/exit()` plus NMI variants. Dependencies/config: architecture hooks from `asm/entry-common.h`, context tracking, tracing, lockdep, preemption, dynamic static calls/keys, and NO_HZ/RCU behavior. Risks/study notes: this header is all about ordering guarantees; many comments explicitly describe non-instrumentable regions and interrupt state requirements, so the main study point is transition sequencing rather than data structure complexity.
