# Research: sources/gcc/gcc/testsuite/gcc.dg/bitintext.h

## Purpose
This header is a reusable testsuite support fixture for _BitInt front-end typing, lowering, ABI width handling, and optimization correctness. It centralizes helper macros and helper routines so multiple `_BitInt` runtime tests can share the same width, padding-bit, and extension checks without duplicating implementation detail. The executable surface is concentrated in do_copy. The motivating note in the file is `Promote a _BitInt type to include its padding bits.`.

## Important APIs/Data Structures
- Function definitions under test: do_copy.
- Declared helper or external entry points: __builtin_memcpy, do_copy, BEXTC1.
- Preprocessor helpers shaping the testcase: S, CEIL, PROMOTED_SIZE, BEXTC1, BEXTC.
- GCC-specific attributes exercised directly: gnu::noipa.
- Compiler builtins referenced explicitly: __builtin_memcpy, __builtin_clrsbg, __builtin_choose_expr, __builtin_popcountg, __builtin_abort.
- The header also defines `_BitInt`-width introspection and extension-check macros (`S`, `CEIL`, `PROMOTED_SIZE`, `BEXTC1`, `BEXTC`) that other tests import as shared validation primitives.

## Control Flow
Control reaches the interesting behavior through do_copy. Visible control constructs include 4 `if` occurrences, 3 `while` occurrences. Failure is signaled by `abort`/`__builtin_abort`, giving the testsuite an unambiguous runtime oracle.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_memcpy, __builtin_clrsbg, __builtin_choose_expr, __builtin_popcountg, __builtin_abort.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. As a support header, its integration point is inclusion by sibling `_BitInt` tests that reuse its helper macros to validate promoted storage and padding-bit behavior. The source path `sources/gcc/gcc/testsuite/gcc.dg/bitintext.h` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Attribute-driven behavior can drift when inlining, IPA, or target hook behavior changes, especially for `noipa` and layout-affecting annotations. Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 46 source lines, 1500 bytes, 0 directive categories, mode `compile`. Runtime assertion paths terminate with `abort`, which is the dominant failure signal for run tests. As a header, its build signal comes indirectly from the sibling tests that include it rather than from an independent harness entry.
