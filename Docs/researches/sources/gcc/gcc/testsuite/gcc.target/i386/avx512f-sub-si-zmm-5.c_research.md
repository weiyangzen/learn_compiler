# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-sub-si-zmm-5.c

## Purpose

This file is a compile-only AVX-512F code-generation test for none visible in this file. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vpsubd`, `vpbroadcastd` or related encodings in the assembler output.

## Important APIs/Data Structures

- Key vector and mask types: `__m512i`.

## Control Flow

Control flow is intentionally straight-line so the backend sees a minimal intrinsic pattern with little high-level noise.

## Dependencies

Includes `"avx512-binop-5.h"`. Compilation is forced with options `-mavx512f -O2`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 1 assembler occurrence scan, 1 negative assembler scan.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-mavx512f -O2`. Post-build positive validation looks for `vpsubd` in the generated assembler or dumps. Negative validation ensures patterns such as `vpbroadcastd` do not appear in the generated assembler.
