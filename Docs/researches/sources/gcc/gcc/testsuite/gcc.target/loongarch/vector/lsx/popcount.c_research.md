# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/popcount.c

## Purpose
This file checks whether GCC recognizes Kernighan's loop-based population-count idiom and canonicalizes it to an internal popcount form during optimization. It is an optimizer test rather than a backend semantic test.

## Important APIs/Data Structures
The only function is `PopCount(long b)`, which uses the classic `b &= b - 1` loop and increments a counter. The important harness directive is `scan-tree-dump-times "__builtin_popcount|\\.POPCOUNT" 1 "optimized"`.

## Control Flow
`PopCount` initializes a counter and repeatedly clears the lowest set bit until `b` reaches zero. The optimizer is expected to detect this pattern and replace or annotate it as a popcount operation in the optimized dump.

## Dependencies
This file depends on GCC dump infrastructure rather than on runtime support. It is compiled with `-O2 -mlsx -fdump-tree-optimized`.

## Integration Points
The test sits above final instruction selection, checking the GIMPLE optimization pipeline. It still lives under the LSX target directory because the target configuration may affect whether the builtin form is worth exposing downstream.

## Risks
Tree-dump pattern tests are brittle because dump syntax can change even when optimization quality remains acceptable. The file also does not inspect assembly, so it cannot confirm that the recognized popcount eventually becomes the preferred machine instruction sequence.

## Test/Build Signals
The build signal is the optimized dump. The pass condition is exactly one occurrence matching `__builtin_popcount` or `.POPCOUNT` in that dump.
