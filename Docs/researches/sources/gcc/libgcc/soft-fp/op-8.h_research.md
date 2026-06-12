# Research: sources/gcc/libgcc/soft-fp/op-8.h

## Purpose
Supplies a minimal eight-word fraction backend, primarily to support double-width intermediates for very wide operations. In this subset it acts mostly as support infrastructure for `op-4.h` and quad-precision math.

## Important APIs/data structures
Key interfaces are `_FP_FRAC_DECL_8`, `_FP_FRAC_SET_8`, `_FP_FRAC_HIGH_8`, `_FP_FRAC_LOW_8`, `_FP_FRAC_SLL_8`, `_FP_FRAC_SRL_8`, `_FP_FRAC_SRS_8`, `_FP_FRAC_ADD_8`, `_FP_FRAC_SUB_8`, `_FP_FRAC_CLZ_8`, `_FP_FRAC_COPY_4_8`, and `_FP_FRAC_COPY_8_4`.

## Control flow
The macros are explicit loops over eight-element word arrays. Shift helpers split the operation into a whole-word skip and a residual bit shift, then move data across the array accordingly. Sticky-right-shift logic accumulates all dropped words and fractional residues before setting the low-bit sticky indicator. Addition and subtraction walk the arrays from low to high words while propagating carry or borrow.

## Dependencies
Requires `_FP_W_TYPE`, `_FP_I_TYPE`, `_FP_W_TYPE_SIZE`, `__FP_CLZ`, and format-specific constants like `_FP_HIGHBIT_DW_*`. Unlike the smaller backends, this header intentionally exposes only the subset of operations needed by `op-4.h` in the current code base.

## Integration points
Included by `soft-fp.h` and used indirectly by the four-word backend for wide multiply results. It is not normally selected directly by a format header in this subset, but quad-precision operations on 32-bit-word hosts rely on it through their double-width products.

## Risks
Array-based multiword arithmetic is easy to get wrong and expensive to expand inline. Because this header exists mostly for intermediates, bugs may hide until a multiply or FMA path exercises them rather than in simple pack/unpack scenarios.

## Test/build signals
The opening comment explicitly says only a few things are needed for `op-4`, which is a strong maintenance signal that the interface is intentionally incomplete. Build success depends on the including environment providing the expected low-level types and helper macros.
