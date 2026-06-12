# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/nmad_f32.c

## Purpose
This file validates 32-bit floating-point negative fused multiply-add lowering for SVE. It ensures `svnmad` intrinsics generate the expected fused instruction family under different operand ties.

## Important APIs/Data Structures
The important APIs are `svnmad_f32_m`, `svnmad_f32_z`, `svnmad_f32_x`, `svnmad_n_f32_m`, `svnmad_n_f32_z`, `svnmad_n_f32_x`, and overloaded `svnmad_m`, `svnmad_z`, `svnmad_x`. The harness uses `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD`. The main data types are `svfloat32_t`, scalar `float`, and `svptrue_b32`.

## Control Flow
The file covers vector-vector, scalar-register via `s4`, and immediate `2` forms across `_m`, `_z`, and `_x` predicate modes. Tied1/tied2/tied3 layouts represent different destination and source aliasing patterns. Some cases accept `fnmla` instead of `fnmad` because a tied negative-accumulate shape is algebraically equivalent and sometimes preferable for code generation.

## Dependencies
It depends on `test_sve_acle.h` and the standard `check-function-bodies` DejaGnu pass for final validation.

## Integration Points
This file is a contract between ACLE fused-operation APIs and the SVE floating-point fused multiply-add/subtract instruction selector. It verifies that typed and overloaded spellings, scalar materialization, and predicate modes all interact correctly.

## Risks
Operand-order rewrites are the main risk because fused negative operations have several equivalent instruction encodings. Backend refactors can also change when `movprfx` is needed or which of `fnmad` and `fnmla` is considered canonical.

## Test/Build Signals
Success comes from `check-function-bodies` matching all 35 generated functions. Expected instructions include `fnmad`, `fnmla`, `movprfx`, `fmov`, and `ptrue`.
