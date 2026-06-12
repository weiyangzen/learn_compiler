# Research: sources/gcc/gcc/testsuite/gcc.target/visium/block_move.c

## Purpose
This test validates that the GR6 Visium backend uses the `bmd` block-move instruction for a simple `memset`/`memcpy`/`memcmp` workflow. It is both a target capability check and a regression against falling back to scalar loops.

## Important APIs/Data Structures
The file defines `foo()` around the builtins `__builtin_memset`, `__builtin_memcpy`, and `__builtin_memcmp`, and calls `abort()` if the copied block does not match. The fixed `LEN` constant controls the transfer size.

## Control Flow
`foo` allocates two local arrays, fills the source array, copies it to the destination, then compares the results and aborts on mismatch. The runtime control flow is ordinary, but the compile-time intent is to force one recognizable bulk-move instruction.

## Dependencies
The test depends on GR6 support (`-mcpu=gr6`), explicitly skips GR5, and uses the directives `/* { dg-do compile } */`, `/* { dg-skip-if "no bmd in gr5" { "visium*-*-*" } { "-mcpu=gr5" } { "" } } */`, `/* { dg-options "-O -mcpu=gr6" } */`, `/* { dg-final { scan-assembler "bmd" } } */`.

## Integration Points
It ties GCC's generic memory builtin expansion to a Visium-specific block transfer instruction. That is a high-value integration point because these builtins are common and can heavily affect generated code size.

## Risks
Target tuning, size heuristics, or builtin expansion policy changes can divert code generation away from `bmd`. The stack-allocated arrays also make this test sensitive to backend decisions about frame layout and inlining of memory operations.

## Test/Build Signals
The test passes only if assembly contains `bmd`. The source's explicit scanner directives are: /* { dg-final { scan-assembler "bmd" } } */.
