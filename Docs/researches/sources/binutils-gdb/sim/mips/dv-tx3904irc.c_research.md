# Research: sources/binutils-gdb/sim/mips/dv-tx3904irc.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mips/dv-tx3904irc.c`
- Purpose: TX3904 interrupt-controller device model, including register bank, source-level configuration, and interrupt-priority output signaling.
- Important symbols/configuration: internal regs `ISR/IMR/ILR0..3`; ports for external/internal interrupt sources and output `ip`; `ILR_GET` extracts per-source priority; `tx3904irc_port_event` decides whether to emit CPU interrupt levels.
- Dependencies/integration: attaches MMIO region via `reg` property, uses simulator hardware/property APIs, byte-order helpers `H2T_4/T2H_4`, and emits output on `IP_PORT` for downstream CPU device consumption.
- Risks/study notes: comment states no support for multiple concurrent interrupts and edge-trigger assumptions for external sources; macro `NR_SOURCES` references `TMR3_PORT`, which is not defined in the visible enum, so this subset shows a probable compile-time bug or hidden mismatch.
