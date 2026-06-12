# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bw-vpalignr-4.c

## Purpose
This file is a compile-only encoding test that verifies GCC emits the expected AVX-512BW instruction forms and masking variants in assembly. The test is driven by `f1` and sibling helper functions.

## Important APIs/Data Structures
- Vector typedefs: `V1`, `V2`, `V3`, `V4`, `V5`, `V6`.
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`.
- Compiler builtins: `__builtin_shuffle`.

## Control Flow
- Control enters through `f1`, `f2`, `f3`, `f4`..., each of which is a small kernel designed to trigger one lowering path.
- The implementation is mostly straight-line code with no dynamic control flow beyond returns.
- After code generation, DejaGnu matches the emitted assembly against explicit regex patterns so encoding shape is part of the observable behavior.

## Dependencies
- The file depends mainly on GCC vector extensions, DejaGnu directives, and the AVX-512BW-enabled compiler configuration requested in the header comments.

## Integration Points
- Compiler integration depends on the requested options: `-O2 -mavx512vl -mavx512bw -masm=att`.
- Builtins are the direct C-level hook into GCC-specific conversion or target helper expansion, so middle-end folding is part of the contract.
- Successful integration is judged by compilation artifacts, dump output, or assembler acceptance rather than by runtime execution.

## Risks
- The main risk is brittle instruction selection: GCC could still compute the right value while regressing to a different opcode, extra move, or missing mask form that this test is meant to catch.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2 -mavx512vl -mavx512bw -masm=att`.
- Post-build checks: assembler-times: `vpalignr\[^\n\r]*\\\$6\[^\n\r]*%xmm16\[^\n\r]*%xmm16\[^\n\r]*%xmm16`; assembler-times: `vpalignr\[^\n\r]*\\\$10\[^\n\r]*%xmm16\[^\n\r]*%xmm16\[^\n\r]*%xmm16`; assembler-times: `vpshufd\[^\n\r]*\\\$147\[^\n\r]*%xmm16\[^\n\r]*%xmm16`; assembler-times: `vpermilps\[^\n\r]*\\\$147\[^\n\r]*%xmm16\[^\n\r]*%xmm16`; assembler-times: `vpermilpd\[^\n\r]*\\\$1\[^\n\r]*%xmm16\[^\n\r]*%xmm16`.
