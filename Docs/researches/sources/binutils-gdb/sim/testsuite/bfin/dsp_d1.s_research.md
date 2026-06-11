# Research: sources/binutils-gdb/sim/testsuite/bfin/dsp_d1.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_d1.s`
This file tests circular-buffer pointer progression over a small `.space` buffer with multiple modifiers and access widths. The expected pointer offsets after `[I0 ++ M1]`, `[I0 ++]`, `[I0 --]`, and `W [I0 ++]` prove wrap-around and address advancement semantics for both word and long accesses. It integrates as a more procedural companion to the macro-heavy `cir1.s`.
