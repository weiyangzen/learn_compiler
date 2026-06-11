# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-fp8.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-fp8.s`
Positive SVE FP8 conversion coverage for `bf1cvt/bf2cvt/...`, `f1cvt/f2cvt/...`, `bfcvtn`, `fcvtn`, `fcvtnb`, and `fcvtnt`, with macros capturing representative valid register arrangements. It exercises both direct register forms and ranged-source narrowing forms, so it sits at the encoder/parser boundary for the new FP8 feature set.
