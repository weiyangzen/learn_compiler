# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vect-rebuild.c

## Purpose

This file is a compile-only AVX-512F code-generation test for none visible in this file. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `unpck`, `valign`, `v?extract(f128|f64x2` or related encodings in the assembler output.

## Important APIs/Data Structures

- The file relies mostly on the builtin AVX-512F types and helper entry points visible through its includes and DejaGNU directives.

## Control Flow

Control flow is intentionally straight-line so the backend sees a minimal intrinsic pattern with little high-level noise.

## Dependencies

Compilation is forced with options `-O -mavx512vl -mavx512dq -fno-tree-forwprop`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 2 negative assembler scans, 1 assembler occurrence scan.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-O -mavx512vl -mavx512dq -fno-tree-forwprop`. Post-build positive validation looks for `v?extract(f128|f64x2` in the generated assembler or dumps. Negative validation ensures patterns such as `unpck`, `valign` do not appear in the generated assembler.
