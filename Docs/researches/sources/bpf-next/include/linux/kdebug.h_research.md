# Research: sources/bpf-next/include/linux/kdebug.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kdebug.h`
- Purpose: generic die-notifier interface for architecture fault/exception reporting.
- Important symbols: `struct die_args`, `register_die_notifier()`, `unregister_die_notifier()`, `notify_die()`.
- Dependencies: architecture-specific `enum die_val` and register state from `<asm/kdebug.h>`.
- Integration role: lets subsystems observe fatal/debug exception events in a uniform way across architectures.
- Risks: this is fault-path infrastructure, so notifier users must be extremely conservative about what they do in callbacks.
- Study notes: `die_args` packages trap number, signal, error code, and regs as the standard event payload.
