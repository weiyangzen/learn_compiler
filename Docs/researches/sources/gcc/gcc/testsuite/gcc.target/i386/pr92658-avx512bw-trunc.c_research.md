# Research: sources/gcc/gcc/testsuite/gcc.target/i386/pr92658-avx512bw-trunc.c

## Purpose

This file is a compile-only regression test and assembler pattern check in the GCC `gcc.target/i386` testsuite.

It is tagged against PR target/92658 and exists to keep that target-specific bug or code-generation regression from reappearing.

The main outcome is not the source-level result but whether later compiler stages emit or avoid specific low-level patterns.

## Important APIs/Data Structures

Functions defined in this file: `truncwb_512`, `truncwb_256`, and `truncwb_128`.

Attributes that materially affect behavior: vector_size (16, vector_size (32, vector_size (64, and vector_size (8.

## Control Flow

Execution moves across 3 locally defined functions: `truncwb_512`, `truncwb_256`, and `truncwb_128`.

The body is mostly straight-line expressions, which is typical for a code-generation minimizer.

After compilation, the harness continues into post-processing checks over emitted assembly or dumps, which is effectively the final control-flow step for the test case.

## Dependencies

The file depends on the DejaGnu/GCC testsuite harness through `dg-*` directives embedded in comments.

Key harness options/predicates include `{ dg-do compile }` and `{ dg-options "-O2 -ftree-vectorize -mavx512bw -mavx512vl -mprefer-vector-width=512" }`.

## Integration Points

This source integrates with GCC as a black-box regression input: the testsuite compiles it with the annotated x86 options and then inspects the result according to the directives.

Post-compile integration with the harness is expressed through checks such as `scan-assembler-times` on `vpmovwb`.

## Risks

Primary maintenance risks: assembler regex checks can be brittle across harmless instruction scheduling or naming changes.

## Test/Build Signals

DejaGnu directives present: `{ dg-do compile }`, `{ dg-options "-O2 -ftree-vectorize -mavx512bw -mavx512vl -mprefer-vector-width=512" }`, and `{ dg-final { scan-assembler-times "vpmovwb" 3 } }`.

Observable success signals include scan-assembler-times `vpmovwb`.

At minimum the file must compile successfully under the stated options before any post-pass scans are evaluated.
