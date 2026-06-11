# Research: sources/bpf-next/arch/um/os-Linux/signal.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/signal.c`
Purpose: core host signal framework for UML, including async IRQ-like signal deferral, timer delivery, and hard-blocking for external time-travel. Important symbols: `sig_info[]`, `sig_handler_common()`, `signals_enabled`, `signals_pending`, `block_signals()/unblock_signals()`, `set_handler()`, `deliver_alarm()`, `block_signals_hard()/unblock_signals_hard()`. Dependencies: host sigaction/ucontext, UML signal handlers from kernel files, time-travel hooks, SMP local IPI enable/disable, and alt signal stacks. Integration role: arbitrates when host signals become guest interrupts/faults versus deferred pending work, which is central to UML concurrency semantics. Risks/study notes: this is another high-complexity file; ordering between `signals_enabled`, pending bits, and time-travel hard-block counters is subtle, and comments explicitly document race-avoidance logic.
