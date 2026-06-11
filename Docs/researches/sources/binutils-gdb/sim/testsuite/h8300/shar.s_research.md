# Research: sources/binutils-gdb/sim/testsuite/h8300/shar.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/shar.s`
- Purpose: exhaustive H8 `shar` regression covering arithmetic right shift on byte/word/long operands, both single-bit and immediate-count forms, with H8SX-only memory addressing variants.
- Important symbols/configuration: `sim_cpu` gates ISA variants; `byte_dest`, `word_dest`, `long_dest` are mutable fixtures; labels follow `shar_<size>_<mode>_<count>`. Commented `;;; .word/.long` lines document expected encodings.
- Dependencies/integration: relies heavily on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc) for machine setup, CCR assertions, register pattern setup, and fail/pass exits. Exercises assembler, linker target selection, and simulator execution/flag behavior together.
- Risks: repeated hand-written blocks make copy/paste mistakes likely; some checks already look suspicious (`test_gr_a5a5 2` duplicated where `1` is expected in some abs cases). Memory fixtures are reset manually after each mutation, so a missed reset can cascade failures.
- Study notes: good reference for H8SX addressing syntax (`@er0+`, `@-er0`, `@(disp:16,er0)`, `@sym:32`) and for expected CCR semantics of arithmetic right shift preserving sign.
