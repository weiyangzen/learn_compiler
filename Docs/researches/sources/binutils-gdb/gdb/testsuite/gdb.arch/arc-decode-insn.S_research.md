# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-decode-insn.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-decode-insn.S`
Large instruction-decoding matrix for ARC branch/jump forms. It defines compile-time constants describing expected targets, delay-slot presence, and condition codes for many forms of `j`, `jcc`, `jl`, `jlcc`, `b`, `bbit`, `bcc`, `bi`, `bl`, `brcc`, `jli_s`, `leave_s`, and `lpcc`, with per-test `*_start`/`*_end`/`*_target` symbols. Integration role is explicit decoder validation: the assembly embeds its own expected metadata for the test harness to compare against GDB decoding. Risk is sheer breadth and macro-guard complexity; study it as a catalog of encoding families.
