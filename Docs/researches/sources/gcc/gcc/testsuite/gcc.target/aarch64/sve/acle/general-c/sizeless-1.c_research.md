# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/sizeless-1.c

## Purpose
Acts as a broad language-conformance test for sizeless SVE types under ordinary GNU C without a fixed vector-bit setting. It verifies which declarations, expressions, pointer operations, initializers, and function forms are legal for a sizeless vector type like `svint8_t`.

## Important APIs/Data Structures
Key SVE/SME data types: `svbool_t`, `svint16_t`, `svint32_t`, `svint8_t`.
Local entry points: `statements`, `new_style_param`, `good_return_sve_sc`, `bad_return_sve_sc`.
Header surface: `arm_sve.h`.

## Control Flow
The file is organized as a battery of declarations plus the large `statements` function. Each code region targets a language rule: storage duration, arrays, fields, `sizeof`, `_Alignof`, initializers, pointer arithmetic, conditionals, varargs, and return/parameter typing. Valid uses are kept beside invalid ones to pin down the exact border of support.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.
There are no ACLE intrinsic calls to sequence here; the compiler front end or backend is being tested through ordinary C constructs, inline asm constraints, or macro-generated type checks instead.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=gnu99`.

## Integration Points
This test is deeper than ACLE overload checking: it exercises GCC C front-end support for sizeless types defined by `arm_sve.h` and how those types participate in core language semantics.

## Risks
Because it leans on parser, type checker, and warning behavior all at once, even unrelated front-end cleanups can shift warnings or error wording. It also encodes assumptions about how many explicit initializer elements a sizeless vector accepts before becoming “excess” in the unspecified-width mode.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
Explicit options: -std=gnu99.
