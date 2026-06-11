# Research: sources/binutils-gdb/gas/testsuite/gas/avr/gccisr-01.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/avr/gccisr-01.s`
Macro-driven AVR ISR test for `__gcc_isr`, probing automatic save/restore decisions through `__gcc_isr.n_pushed` across several usage patterns. The main study point is how instruction content changes inferred clobbers (`SREG`, zero register, temp, general registers).
