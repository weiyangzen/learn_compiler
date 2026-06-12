# Research: sources/gcc/gcc/testsuite/gcc.target/mips/p5600-bonding.c

## Purpose
Targeted MIPS backend test for p5600-bonding.c, using a small source snippet to verify instruction selection, ABI behavior, or a previously reported regression.

## Important APIs/data structures
Top-level functions: `memory_operation`.
Attributes that shape ABI or codegen: `vector_size((16`.

## Control flow
Top-level flow is split across 1 small function(s): `memory_operation`. Looping appears in `memory_operation`, usually to make the backend emit repeated load/store or hazard-handling sequences.

## Dependencies
Backend configuration is primarily supplied by `-dp isa=p5600 -mtune=p5600 -mno-micromips -mno-mips16`. Source-level attributes steering lowering: `vector_size((16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-dp isa=p5600 -mtune=p5600 -mno-micromips -mno-mips16`.
- Skip conditions: Bonding needs peephole optimization..
- Post-compile validation uses `assembler` x1. Representative patterns include `join2_`.
