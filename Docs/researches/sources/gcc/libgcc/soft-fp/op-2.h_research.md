# Research: sources/gcc/libgcc/soft-fp/op-2.h

## Purpose
Implements the two-word fraction backend for soft-fp. It gives the macro layer a way to represent and manipulate values whose working fraction spans two machine words, which is the basis for some double- precision and quad-precision configurations.

## Important APIs/data structures
Key interfaces include `_FP_FRAC_DECL_2`, `_FP_FRAC_COPY_2`, `_FP_FRAC_SLL_2`, `_FP_FRAC_SRL_2`, `_FP_FRAC_SRST_2`, `_FP_FRAC_SRS_2`, `_FP_FRAC_ADD_2`, `_FP_FRAC_SUB_2`, `_FP_FRAC_CLZ_2`, `_FP_UNPACK_RAW_2`, and `_FP_PACK_RAW_2`. The header also defines internal helpers such as `__FP_FRAC_SET_2`, `__FP_CLZ_2`, and multiword multiplication front-ends like `_FP_MUL_MEAT_2_wide`.

## Control flow
Most operations are expressed as statement expressions or small macro blocks that propagate carries and borrows across the low/high words. Shift helpers handle both intra-word and cross-word movement, with sticky variants OR-ing dropped information into the low bit. Arithmetic uses either direct helper macros like `add_ssaaaa`/`sub_ddmmss` or structurally equivalent fallbacks guarded by a disabled `#if 0` block.

## Dependencies
Requires `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_W_TYPE_SIZE`, and the longlong-style carry helpers made visible through `soft-fp.h`. It also relies on format-specific unions with `frac0`/`frac1` bit-fields and on `__FP_CLZ` for normalization-related leading-zero counts.

## Integration points
Included transitively by `soft-fp.h` and used by format headers that map a floating format onto two soft-fp words, notably the 64-bit-word branch of `quad.h`. The higher-level arithmetic and conversion macros in `op-common.h` assume these interfaces exist when `wc == 2`.

## Risks
This header relies heavily on GNU extensions such as statement expressions and on external carry/borrow helpers being correct for the target ABI. Multiword shifts and sticky-bit logic are historically error-prone, and because many operations are macros, repeated evaluation hazards remain a concern if callers pass expressions with side effects.

## Test/build signals
The active path undefines and redefines `__FP_FRAC_ADDI_2`, `__FP_FRAC_ADD_2`, and related macros to use longlong primitives, which is a strong build-time signal that the environment is expected to provide them. No file-local assertions verify that contract beyond successful macro expansion.
