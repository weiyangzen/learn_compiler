# Research: sources/binutils-gdb/sim/m32c/int.h

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/int.h`
Small interface header for interrupt injection helpers: `trigger_fixed_interrupt`, `trigger_based_interrupt`, and `trigger_peripheral_interrupt`. It exists so timer/memory/peripheral code can raise architectural interrupts without pulling in `int.c` internals. No visible risks beyond the intentionally tiny API surface.
