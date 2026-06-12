# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_f32_x2.c

## Purpose
This test validates 2-register non-temporal float32 tuple loads in the SVE2.1 ACLE implementation. It confirms that `svldnt1_f32_x2` and the overloaded `svldnt1_x2` become `ldnt1w` loads with correct direct, indexed, immediate, and `vnum` addressing.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` expands the per-case harness functions.
- The relevant data types are `svfloat32x2_t` and `float32_t`.
- The file exercises `svldnt1_f32_x2`, `svldnt1_x2`, `svldnt1_vnum_f32_x2`, and `svldnt1_vnum_x2`.
- Address formation is expressed through base pointers, `svcntw()` VL counts, tuple destinations, and predicate-as-counter registers.

## Control Flow
Once the target directives are in place, the file defines a sequence of test functions. The sequence checks base addressing, `x0 + x1` indexed addressing with `lsl #2`, positive and negative VL displacements including `m18` via `addvl`, alternate tuple destinations, remapped `pn0` and `pn7` inputs, and a dynamic `vnum_x1` case that allows either multiply-add or separate multiply lowering.

## Dependencies
The only direct source dependency is `test_sve_acle.h`, which must provide the macros and ACLE declarations used here. The rest of the file depends on GCC target pragmas and DejaGnu directives to put the backend in the right feature mode.

## Integration Points
This file sits at the boundary between ACLE overload resolution and AArch64 instruction selection. Its regexes prove that float32 tuple loads consistently choose the word-sized non-temporal mnemonic `ldnt1w` rather than an incorrect scalar or temporal form.

## Risks
The test is resilient to some constant materialization choices, but it can still fail if backend canonicalization changes register naming or offset formation. The `m18` `addvl` case and the variable `vnum_x1` case are especially likely to detect code-motion or pattern changes.

## Test/Build Signals
The file uses `dg-do assemble` when SVE2.1 assembly is supported and compile-only fallback otherwise. The final non-ILP32 `check-function-bodies` run is the authoritative signal that the expected `ldnt1w` patterns are present.
