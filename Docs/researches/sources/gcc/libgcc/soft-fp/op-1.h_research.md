# Research: sources/gcc/libgcc/soft-fp/op-1.h

## Purpose
Defines the one-word fraction backend used by soft-fp formats whose fraction and work bits fit inside a single machine word. It supplies the low-level storage, shifting, sticky-bit, raw pack/unpack, multiplication, and division primitives that format headers such as `single.h` build on.

## Important APIs/data structures
Core macros include `_FP_FRAC_DECL_1`, `_FP_FRAC_COPY_1`, `_FP_FRAC_SET_1`, `_FP_FRAC_SLL_1`, `_FP_FRAC_SRL_1`, `_FP_FRAC_SRST_1`, `_FP_FRAC_SRS_1`, `_FP_UNPACK_RAW_1`, and `_FP_PACK_RAW_1`. The header also defines one-word multiply helpers such as `_FP_MUL_MEAT_1_imm`, `_FP_MUL_MEAT_1_wide`, and `_FP_MUL_MEAT_1_hard`, plus division helpers like `_FP_DIV_MEAT_1_imm`.

## Control flow
Everything here is macro-expanded inline. Shifts are optimized for constant one-bit cases with `__builtin_constant_p`. Sticky-right-shift helpers preserve information about discarded bits in the least significant bit. The multiply helpers either use direct wide host arithmetic, a caller-supplied wide multiply primitive, or a manual split-word algorithm; the division helper aligns the numerator, invokes an abstract quotient/remainder primitive, and folds any nonzero remainder into a sticky bit.

## Dependencies
Relies on types and constants supplied earlier by `soft-fp.h`, such as `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_W_TYPE_SIZE`, `_FP_OVERFLOW_*`, `_FP_HIGHBIT_DW_*`, and the format-specific `_FP_UNION_*` layout macros. Several helpers also assume external primitives like `doit`, `_FP_FRAC_DECL_2`, and `__FP_CLZ`.

## Integration points
This is included by `soft-fp.h`, then consumed indirectly by `single.h` and any other one-word format front-end. Wrapper files such as `negsf2.c`, `subsf3.c`, `truncsfbf2.c`, and `unordsf2.c` all depend on these primitives through the higher-level macros.

## Risks
The macros depend on GNU C features and on precise host-width assumptions. The immediate multiply path is only valid when the host can hold the doubled fraction width, while the fallback algorithms are easy to break with off-by-one mistakes in normalization or sticky-bit handling. Because these are macros, side effects in arguments would be dangerous.

## Test/build signals
There are no standalone tests in the header, but the comments explicitly describe which algorithms assume wide host arithmetic and which are generic fallbacks. Successful builds require the including environment to provide the expected helper macros and types before the macros are instantiated.
