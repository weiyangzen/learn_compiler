# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-14.c

## Purpose
This file targets near-duplicate 64-bit constants under baseline `rv64gc`. Several pairs differ by only a few bits or by swapping closely related upper/lower pieces, so the test is aimed at incremental constant construction and efficient patch-up of a base value rather than full rebuilds.

## Important APIs/Data Structures
There are 11 `foo_<hex>()` functions. The literal set includes mirrored pairs like `0x7857faae7857f2de` and `0x7857f2de7857faae`, plus values that change only one byte or one small field. The harness scans for `add|addi|bseti|li|pack|ret|sh1add|sh2add|sh3add|slli|srli|xori|or` and expects total count `65`.

## Control Flow
Every function immediately returns a literal. On the backend side, the interesting flow is likely "build a close base pattern, then perturb it" using `xori`, `or`, or extra shifts. The file does not require a single canonical sequence, but it does enforce a shared total budget across the family.

## Dependencies
Dependencies are the RV64GC target, GCC's constant synthesis and combine logic, and DejaGnu compile scanning. As elsewhere in this suite, non-target optimization modes are explicitly skipped.

## Integration Points
This file covers a realistic scenario where backend heuristics can reuse structure between close constants. It interacts with pattern recognizers for repeated halves, near-repeated halves, and low-cost bit tweaks after an initial materialization.

## Risks
The chosen constants are narrowly curated and may overfit one synthesis strategy. Aggregate counting means a regression in the "near-duplicate patch-up" path could be hidden if another constant gets shorter for unrelated reasons.

## Test/Build Signals
Compile-only, requires RV64, excludes `riscv_abi_e`, and uses `-march=rv64gc`. Success is defined by exactly `65` matches in the scan regex that includes `or`, `xori`, and `pack`.
