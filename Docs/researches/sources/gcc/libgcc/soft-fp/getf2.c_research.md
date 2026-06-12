# Research: sources/gcc/libgcc/soft-fp/getf2.c

## Purpose
This file provides `__getf2` for IEEE extended precision values, using the libgcc comparison ABI rather than C's native relational operators. The helper returns ordered and unordered status codes expected by compiler-generated comparison sequences.

## Important APIs/data structures
Important items are the exported comparison symbol, `CMPtype`, `FP_DECL_EX`, `FP_UNPACK_RAW_E`, and `comparison macro`. It also exports alias symbols `__gttf2` that reuse the same implementation.

## Control flow
Each function initializes exception tracking, unpacks both operands in raw form, invokes `comparison macro`, handles any invalid-operation state caused by signaling NaNs or unordered comparisons, and returns the encoded result. Using raw unpacking preserves payload and classification details for the compare macro rather than canonicalizing the values first.

## Dependencies
It depends on `soft-fp.h` and `quad.h` and the comparison semantics embedded in the `soft-fp` macro layer. The exact unordered and exception codes are baked into the macro arguments, so the file is coupled to libgcc's expected integer return convention.

## Integration points
These helpers sit on the boundary between GCC-generated compare sequences and the generic soft-fp engine. Alias declarations let multiple builtin names share one implementation, reducing duplication while preserving the symbol set expected by front ends and back ends.

## Risks
The key risk is semantic mismatch between the encoded return values and what GCC expects for a particular builtin name, especially for unordered results and the inverted conventions used by equality helpers. Because the behavior is concentrated in macro arguments, small changes in those constants can silently break compare lowering.

## Test/build signals
Build signals include the presence of the alias declarations `__gttf2` and clean compilation against the selected format header. There are no file-local tests; correctness is exercised indirectly by compiler and runtime tests for floating-point comparisons.
