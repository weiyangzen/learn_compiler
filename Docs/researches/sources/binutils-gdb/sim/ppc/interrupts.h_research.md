# Research: sources/binutils-gdb/sim/ppc/interrupts.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/interrupts.h`
- Purpose: declarations and documentation for interrupt reasons, pending-state bits, and interrupt entry points.
- Important symbols: `storage_interrupt_reasons`, `program_interrupt_reasons`, pending-bit enum, and `interrupts` struct with `delivery_scheduled` plus `pending_interrupts`.
- Integration role: public interface between CPU/model/device code and `interrupts.c`.
- Risks/study notes: comments clearly separate synchronous vs asynchronous interrupt contracts; callers must remember to invoke `check_masked_interrupts` after MSR changes.
