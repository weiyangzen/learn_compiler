# Research: sources/bpf-next/lib/locking-selftest-rlock-hardirq.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-rlock-hardirq.h`
- Purpose: composition header selecting rwlock read-lock operations plus hardirq context.
- Important symbols/configuration: includes `locking-selftest-rlock.h` then `locking-selftest-hardirq.h`.
- Dependencies/integration: used only by the macro-generated irq-context tests.
- Risks/study notes: ordering matters because later includes define the IRQ macros used by the generic event templates.
