# Chunk Research: chunk_bddcb3fe5b74_0021

Source path: `sources/llvm-project/libcxxabi/test/DemangleTestCases.inc`
Line range: 30201-30237

## Scope

This chunk is the tail of the libc++abi demangler test-case include. It is a data-only initializer fragment consumed by `test_demangle.pass.cpp`, where `const char* cases[][2]` includes `DemangleTestCases.inc` as pairs of mangled input and expected demangled output.

The visible range covers:

- The second half of N1169 fixed-point type expectations, specifically `_Fract` encodings and saturated `_Accum`/`_Fract` encodings.
- A C++23 `std::bfloat16_t` builtin type case.
- Two pointer-authentication vendor qualifier cases using `__ptrauth`.
- A pointer-to-member operator spelling case for `operator->*`.
- AllocToken instrumentation prefix cases, including plain, numbered, nothrow allocation, `.llvm.*` dot suffix, and a non-allocation function.
- The final `// clang-format on` marker for the include file.

There are no functions, classes, macros, runtime branches, or mutable objects defined in this chunk. Its API surface is the test data itself.

## APIs And Data Defined

The chunk contributes string-pair rows to the public test vector `cases` in `sources/llvm-project/libcxxabi/test/test_demangle.pass.cpp`:

- Lines 30201-30206 validate fixed-point `_Fract` builtin encodings `DRs`, `DRt`, `DRi`, `DRj`, `DRl`, and `DRm`, mapping to short, unsigned short, plain, unsigned, long, and unsigned long `_Fract`.
- Lines 30207-30218 validate saturated fixed-point encodings under `DSDA*` and `DSDR*`, mapping to `_Sat ... _Accum` and `_Sat ... _Fract` spellings.
- Line 30220 validates `DF16b` as `std::bfloat16_t` through a two-argument function named `bfloat16add`.
- Lines 30222-30223 validate the vendor extended transformed type syntax `U9__ptrauthI...E` when applied to `int*`, both in a direct pointer parameter and as a template argument/substitution case.
- Line 30225 validates the operator-name encoding `pm` for `C::operator->*(int)`.
- Lines 30228-30236 validate the non-Itanium leading extension `__alloc_token_...` before an `_Z`/`__Z` mangling. Expected output appends `(.alloc_token)` as a dot suffix after the decoded entity and preserves an existing `.llvm.1234` suffix before appending the alloc-token suffix.

## Control Flow

This file has no executable control flow. The effective test flow is supplied by the including test harness:

1. `test_demangle.pass.cpp` includes `DemangleTestCases.inc` inside `const char* cases[][2]`.
2. The harness iterates the array and passes the left-hand string to `abi::__cxa_demangle` or the libc++abi demangling path under test.
3. It compares the produced demangled string with the right-hand expected string.
4. Any mismatch in this chunk points to parser/printing behavior for fixed-point builtin types, `DF16b`, transformed vendor types, operator names, or alloc-token mangling extensions.

The implementation-side parser logic visible outside this chunk lives in `ItaniumDemangle.h`: builtin type handling covers `DF16b` and fixed-point `D[A/R/S]` forms, while top-level parse handling recognizes `__alloc_token_` prefixes and appends the alloc-token suffix.

## State And Data Effects

The chunk itself has no state effects. It initializes static test data through the containing translation unit.

The demangler state exercised by these rows includes:

- Input cursor advancement over multicharacter builtin type encodings such as `DRm`, `DSDAj`, `DSDRl`, and `DF16b`.
- AST node creation for builtin type name nodes, transformed vendor types, function encodings, operator names, template arguments, substitutions, and dot suffix nodes.
- Top-level extension handling for `__alloc_token_` prefixes, including optional decimal payloads that are intentionally not printed.
- Suffix ordering when an existing symbol suffix such as `.llvm.1234` is present before the alloc-token annotation.

No persistent runtime state, filesystem state, allocation policy, or ABI runtime behavior is defined by the include file itself.

## Dependencies

- The direct consumer is `sources/llvm-project/libcxxabi/test/test_demangle.pass.cpp`, which includes this file as array initializer data.
- `sources/llvm-project/libcxxabi/test/itanium_demangle_matches_llvm.sh.test` compares this file against the LLVM copy under `llvm/include/llvm/Testing/Demangle/`, so changes here are expected to remain synchronized with LLVM demangler tests.
- `sources/llvm-project/libcxxabi/src/demangle/ItaniumDemangle.h` contains the parser/printer behavior these cases exercise:
  - `DF16b` is recognized as `std::bfloat16_t`.
  - `DA`, `DR`, and `DSD[A/R]` fixed-point forms map to the expected N1169 spellings.
  - `__alloc_token__Z...` and `__alloc_token_<digits>__Z...` are accepted as top-level extensions and rendered as `(.alloc_token)`.
- The `__ptrauth` rows depend on generic vendor extended type parsing and transformed-type printing, not on the unrelated runtime pointer-authentication code used by exception handling.
- The expected spellings assume the libc++abi/LLVM demangler's formatting conventions for standard-library type names, unsigned literal suffixes, boolean template arguments, and dot suffixes.

## Risks And Invariants

- The rows must remain valid C++ initializer entries. A missing comma or quote would break the including test translation unit.
- Expected strings are exact. Spacing, `std::` qualification, `unsigned` placement, pointer binding, template argument formatting, and suffix order are all part of the test contract.
- The fixed-point section is a matrix. Any parser change must preserve all size/sign variants for both `_Accum` and `_Fract`, including saturated forms.
- `DF16b` is a special spelling, not the general `DF <number> _` binary floating-point path. Accidentally routing it through the generic binary-FP printer would change the expected output.
- The alloc-token prefix parser intentionally ignores optional numeric token values in the printed output. Lines 30232-30234 and 30236 protect that invariant.
- Line 30235 verifies suffix composition: `.llvm.1234` remains attached to the decoded allocation function, then `(.alloc_token)` is appended. Reordering those suffixes would be a behavioral regression.
- The range ends at the file's `clang-format on` marker. Moving or deleting the matching `clang-format off`/`on` markers can cause large mechanical formatting churn in this oversized generated-style test include.

## Unresolved Cross-Chunk References

- Lines immediately before 30201 contain the start of the fixed-point block, including non-`_Fract` and non-saturated `_Accum` cases. This chunk only sees the latter part of that matrix.
- The enclosing array declaration, test iteration, demangler invocation, and assertion reporting are outside this chunk in `test_demangle.pass.cpp`.
- The exact AST node classes and print methods that produce `__ptrauth<...>`, `std::bfloat16_t`, and dot suffix output are outside this chunk in the demangler implementation.
- LLVM's mirrored `DemangleTestCases.inc` copy is not shown here but is relevant because the libc++abi test suite includes a synchronization check.
- Future chunks or implementation files must resolve whether new mangling grammar extensions require matching rows in both libc++abi and LLVM demangler test locations.
