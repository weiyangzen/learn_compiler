# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/reduc_zvfh-10.c

## Purpose
This file is a compile-only PR regression for GCC RVV autovectorization. It preserves a reduced source pattern from a reported bug so the testsuite can detect crashes, missed vectorization, or undesired scalar lowering when compiling with RISC-V vector options.

## Important APIs/data structures
Macro surface: DEF_REDUC_FMAXMIN, TEST_FMAXMIN. File-scope state includes r.

## Control flow
The visible control flow is intentionally small and bug-focused: one or more loops, conditionals, or helper calls shape the exact idiom under test, while success is judged by compilation side effects such as optimized dump contents or assembler patterns rather than program execution. Visible structure counts: 2 loop construct(s), 0 conditional construct(s), 0 `goto` use(s). Attributes appear 1 time(s), usually to freeze inlining/cloning and keep the source shape stable for vectorization.

## Dependencies
Includes: stdint-gcc.h. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
The file integrates with the DejaGnu harness through inline `dg-*` directives, target-specific RVV options, and bottom-of-file `scan-assembler*` or `scan-tree-dump*` checks. The `prNNNNNN` naming ties the case back to a specific GCC bug report or regression cluster.

## Risks
PR files are deliberately minimal and therefore pattern-sensitive. Small optimizer or backend changes can suppress recognition, reintroduce an internal compiler error, or alter code generation enough to trip the harness even when broader functionality still works.

## Test/build signals
4 inline dg directive(s) drive harness mode, target gating, and pattern checks. The file contains explicit dump/assembler expectations for vectorization artifacts or RVV mnemonics. Visible size signals: 23 source lines, 2 loop construct(s), 0 conditional construct(s), 1 attribute marker(s).
