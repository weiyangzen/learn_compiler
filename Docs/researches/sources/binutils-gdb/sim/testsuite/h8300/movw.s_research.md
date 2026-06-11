# Research: sources/binutils-gdb/sim/testsuite/h8300/movw.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/movw.s`
This is the comprehensive `mov.w` regression for the H8 simulator/assembler, covering immediate, register, memory, and H8SX-only memory-to-memory/addressing combinations. Key configuration is `sim_cpu`: plain register and basic forms are common, while H8SX gates 3/4/8-bit immediate encodings, extended displacement/absolute modes, post/pre update forms, and same-register alias cases; `word_src`, `word_dst`, and `word_dst_dec` are the reusable fixtures. It depends heavily on `testutils.inc` macros for register/CCR setup and assertions, and the commented `;;; .word/.long` lines act as encoding documentation; study the aliasing blocks and note the risk that many checks assume the exact `set_grs_a5a5` pattern and correct manual zeroing between cases.
