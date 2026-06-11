# Research: sources/binutils-gdb/sim/m32r/mloop2.in

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/mloop2.in`
Purpose: main-loop template for `m32r2`, including support for paired parallel 16-bit instructions and explicit writeback pseudo-ops.

Important symbols/configuration: `emit_par_finish` emits writeback scache entries using `id1->par_idesc`; `emit_16` can substitute the parallel variant of an instruction; `emit_parallel` and `emit_full_parallel` compile both slots plus a finisher entry. The extractor handles misaligned single-step fetch, serial 32-bit instructions, serial 16-bit pairs, and parallel pairs. `trap || insn` is special-cased and serialized rather than treated as normal parallel execution. Full execution includes `sem2-switch.c`.

Dependencies: depends on generated decode/fill/emit helpers and semantic switch code produced by CGEN with `-parallel-write`.

Integration role: this is the block compiler/executor for the parallel-capable m32r2 core, converting fetched encodings into one or more scache entries that preserve pipeline/writeback behavior.

Risks: complexity is much higher than the base loop. Comments admit exception handling in parallel mode needs revisiting. Parallel compilation expands one architectural pair into multiple internal scache ops (3 fast or up to 6 full), so bugs in `par_idesc` chaining can corrupt writeback ordering. Special-case serialization of `trap || insn` is a visible architectural compromise.

Study notes: the key concept is that parallelism is not executed by a generic scheduler; instead, the compiler emits extra pseudo-instructions that stage execution and writeback explicitly.
