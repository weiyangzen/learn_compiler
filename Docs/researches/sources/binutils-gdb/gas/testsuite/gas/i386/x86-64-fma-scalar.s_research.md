# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fma-scalar.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fma-scalar.s`
Purpose: scalar AVX FMA acceptance test in 64-bit mode.

Important symbols/configuration: `.text`, `_start`, AT&T then Intel syntax. It enumerates all 132/213/231 orderings for `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*` on both `sd` and `ss` forms, each with register and memory-source variants.

Dependencies: depends on GAS handling three-operand AVX FMA syntax and operand order differences between AT&T and Intel forms. Memory coverage is deliberately simple: mostly `(%rcx)` / `[rcx]`.

Integration role: baseline scalar FMA parser/encoder fixture, smaller and more focused than the mixed-width `x86-64-fma.s`.

Risks: no displacement or alternate base/index coverage beyond a single memory form. No negative tests for invalid operand orderings appear here.

Study notes: useful for learning the semantic meaning of 132/213/231 operand permutations, since the two syntax modes expose the same encodings with reversed textual ordering.
