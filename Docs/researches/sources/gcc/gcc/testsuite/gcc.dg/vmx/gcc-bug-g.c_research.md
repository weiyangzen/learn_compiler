# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-g.c

## Purpose
- Encodes a sizable table-driven vector interpolation kernel used as a compile-time stress test for complex VMX dataflow and permutation logic.
- It is nearly the same kernel as `gcc-bug-f.c` but declares an additional external `slope_acos` table, preserving the original bug reproduction context.

## Important APIs and Data Structures
- Important vector temporaries include permutation controls `perm1`, `PerIndex`, `tmpIndex`, table slices `table0`/`table1`, slope slices `slope0`/`slope1`, and widened products `L_tmp0` through `L_tmp3`.
- Key intrinsics are `vec_madds`, `vec_and`, `vec_min`, `vec_sra`, `vec_sl`, `vec_packs`, `vec_perm`, `vec_cmpgt`, `vec_sel`, `vec_mule`, `vec_mulo`, `vec_mergeh`, `vec_mergel`, and `vec_adds`.

## Control Flow
- The function first converts input LSF vectors into table indices and offsets, then performs two rounds of table permutation and selection to gather interpolation bases and slopes.
- Finally it computes even/odd products, repacks them, merges them into lane order, and saturating-adds the interpolated deltas into the two output vectors.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This file integrates with register allocation, permutation lowering, and long chains of VMX temporary values under compile pressure.
- It belongs to the same algorithmic stress-test family as `dct.c`, `fft.c`, and `newton-1.c`, but with heavier dependence on table-driven permutation control.

## Risks
- There is no runtime oracle for the final LSP results, so the source mainly guards against compile failures, ICEs, or obvious lowering mistakes.
- The large number of similarly named temporaries makes manual maintenance error-prone.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- Both files are marked `dg-do compile`, so successful lowering of the full kernel is the intended signal.
- GCC testsuite directives mark this translation unit as a compile-only regression.
