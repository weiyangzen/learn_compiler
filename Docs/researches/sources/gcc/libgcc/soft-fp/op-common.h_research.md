# Research: sources/gcc/libgcc/soft-fp/op-common.h

## Purpose
Defines the shared semantic core of soft-fp: classification, canonicalization, rounding, packing, arithmetic, comparison, extension, and truncation. The tiny `.c` wrappers in this subset mostly exist to route native types into the machinery implemented here.

## Important APIs/data structures
Important macros include `_FP_DECL`, `_FP_UNPACK_CANONICAL`, `_FP_UNPACK_SEMIRAW`, `_FP_PACK_SEMIRAW`, `_FP_PACK_CANONICAL`, `_FP_ADD`, `_FP_SUB`, `_FP_NEG`, `_FP_CMP_UNORD`, `_FP_EXTEND_CNAN`, `FP_EXTEND`, `FP_TRUNC`, and `FP_TRUNC_COOKED`. The central per-value data structure is the triplet of class/sign/exponent plus the fraction storage provided by the `op-*` backends.

## Control flow
Most macros operate as small state machines. `_FP_UNPACK_CANONICAL` switches on the raw exponent to classify normal numbers, zeros, denormals, infinities, and NaNs. `_FP_PACK_SEMIRAW` and `_FP_PACK_CANONICAL` perform rounding, overflow detection, denormal packing, and NaN repair before raw repacking. Arithmetic helpers dispatch on combinations of operand classes, and conversion helpers compare exponent ranges to decide whether to preserve, denormalize, overflow, or quiet NaNs.

## Dependencies
Depends on all lower layers: target hooks and configuration from `soft-fp.h`, format-specific constants from headers such as `single.h` and `quad.h`, and word-manipulation primitives from `op-1.h`, `op-2.h`, `op-4.h`, and `op-8.h`. It also assumes exception macros, NaN-policy knobs, and rounding-mode definitions have already been established by the including environment.

## Integration points
Every soft-fp wrapper in this work item eventually passes through this header. `negsf2.c` and `negtf2.c` depend on `_FP_NEG`, the `sub*` helpers depend on `_FP_SUB`, the `unord*` helpers depend on `_FP_CMP_UNORD`, and all of the truncation files depend on `FP_TRUNC` or `FP_EXTEND` behavior defined here.

## Risks
This file is macro-heavy, mutates operands in place in some helpers, and encodes a large amount of IEEE-754 policy in preprocessor logic. Small edits can have wide ABI consequences across many exported libgcc symbols. A concrete example from this subset is `_FP_SUB`, which conditionally flips the sign bit of the right-hand operand before delegating to shared addition logic; callers must tolerate that mutation.

## Test/build signals
The file contains multiple `_FP_STATIC_ASSERT` uses and a large number of configuration hooks, which is a strong signal that it is meant to compile across many targets with different word sizes and exception policies. There are no embedded tests, so correctness depends on external soft-fp runtime coverage and careful macro instantiation.
