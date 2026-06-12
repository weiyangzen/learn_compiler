# Research: sources/gcc/libgcc/soft-fp/quad.h

## Purpose
Defines the quad-precision front-end for soft-fp. It describes the `TFtype` representation, precision constants, raw union layout, and all `FP_*_Q` wrapper macros that map quad operations onto the shared soft-fp core.

## Important APIs/data structures
Key items are `TFtype`, `union _FP_UNION_Q`, the constant set `_FP_FRACBITS_Q`, `_FP_EXPBITS_Q`, `_FP_EXPBIAS_Q`, `_FP_IMPLBIT_Q`, and the front-end macros `FP_DECL_Q`, `FP_UNPACK_RAW_Q`, `FP_UNPACK_SEMIRAW_Q`, `FP_PACK_RAW_Q`, `FP_PACK_SEMIRAW_Q`, `FP_NEG_Q`, `FP_SUB_Q`, `FP_CMP_UNORD_Q`, and `FP_FMA_Q`.

## Control flow
The header is split on `_FP_W_TYPE_SIZE`. On smaller-word targets it models a quad value as four fraction words with an eight-word double-width product path; on 64-bit-word targets it models the same format as two words with a four-word double-width path. The operational macros are thin wrappers that select the right word count before calling into `op-common.h`.

## Dependencies
Depends on `soft-fp.h` for global policy and on the `op-2`, `op-4`, and `op-8` backends included there. It also requires target-provided type/layout hooks such as `_FP_STRUCT_LAYOUT`, `__BYTE_ORDER`, and `_FP_W_TYPE_SIZE`.

## Integration points
This header is directly included by `negtf2.c`, `subtf3.c`, `unordtf2.c`, and the `trunctf*` conversion helpers in this work item. It is the sole listed description of `TFtype`, so all quad-precision runtime behavior in the subset flows through this front-end.

## Risks
Bit-field layout and endianness are always risky in portable floating-point emulators, and quad precision magnifies that risk because the representation spans multiple words on many targets. The split implementation also means host-word-size regressions can break one build family while leaving another untouched.

## Test/build signals
The header emits a compile-time error if `_FP_W_TYPE_SIZE < 32`, which is a clear build contract. The conditional selection of `FP_DECL_Q` between 4-word and 2-word backends is the most important portability signal for the files that include it.
