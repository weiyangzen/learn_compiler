# Research: sources/binutils-gdb/sim/testsuite/bfin/dsp_s1.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_s1.s`
This is a `BITMUX(...)(ASR)` test over two source registers and accumulator `A0`. It loads known patterns from `data0`, runs two scenarios, and checks the shifted registers plus the inserted/sign-propagated bits now visible in `A0.w` and `A0.x`. Integration role: special shift/bit-manipulation semantics with accumulator destinations.
