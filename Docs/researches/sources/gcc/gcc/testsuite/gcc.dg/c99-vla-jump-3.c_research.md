# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-vla-jump-3.c

## Purpose
This file is the variably modified (VM) type counterpart to the VLA jump regression tests. It verifies that GCC rejects `goto` statements that jump into the scope of declarations whose type is variably modified, even when the declaration is a `typedef` to a pointer-to-VLA type rather than a direct VLA object. The file isolates that rule with a broad matrix of label/goto placements.

## Important APIs/Data Structures
- DejaGnu harness directives define the contract:
  - `dg-do compile` restricts the test to compilation.
  - `dg-options "-std=iso9899:1999 -pedantic-errors"` enforces strict ISO C99 semantics.
  - `dg-error "jump into scope of identifier with variably modified type"` flags cases that must be rejected.
- The core declarations are variably modified typedefs such as `typedef int (*b)[n];`. These do not allocate a VLA object directly, but they still introduce identifiers with variably modified type and therefore the same jump restriction.
- The matrix is encoded as 289 functions `fc0` through `fc288`.

## Control Flow
- Every function encodes a specific jump/label arrangement using nested compound statements and a target label `a`.
- The semantic question is whether control reaches label `a` by entering a scope that already contains one or more variably modified typedef declarations.
- Inner declarations `b` through `j` are placed across sibling and nested blocks so the test covers:
  - entering the first nested VM scope,
  - landing inside deeper nested VM scopes,
  - landing after a VM declaration inside the same block,
  - crossing unrelated blocks where the jump should remain legal.
- Unlike `c99-vla-jump-2.c`, the declarations are typedefs rather than automatic array objects, which confirms the front end tracks the C notion of “variably modified type” and not only stack-allocated VLAs.
- File-level signal:
  - 289 total test functions.
  - 177 functions are expected to fail with the scope-jump diagnostic.

## Dependencies
- Depends on GCC front-end semantic checks for labels/gotos and scope-sensitive handling of variably modified typedef declarations.
- Depends on the DejaGnu testsuite parser for `dg-do`, `dg-options`, and `dg-error`.
- Uses only language features from ISO C99; there are no includes or external helper definitions.

## Integration Points
- Integrated into the `gcc.dg` C compiler regression suite.
- Covers the same semantic subsystem as the VLA tests but through a different declaration form, protecting against regressions where GCC might special-case actual VLA objects and forget VM typedefs.
- Serves as a companion to:
  - `c99-vla-jump-1.c` for simpler direct-VLA cases,
  - `c99-vla-jump-2.c` for dense VLA matrix coverage,
  - `c99-vla-jump-4.c` for denser VM coverage,
  - `c99-vla-jump-5.c` for `switch`-statement interactions.

## Risks
- The declarations are terse and highly repetitive, so the semantic difference between “VLA object” and “typedef to VM type” is easy to miss during maintenance.
- Diagnostic-text coupling makes the test brittle against harmless wording changes.
- Because the file compresses each case into a single line, accidental edits can silently change the scope boundary under test.
- The matrix checks acceptance/rejection only; it does not expose which internal analysis path produced the error, so a different but still text-matching failure mode could pass unnoticed.

## Test/Build Signals
- Compile-only regression test; no runtime behavior exists.
- The expected toolchain mode is strict C99 with pedantic errors enabled.
- A successful testsuite run requires:
  - all 177 marked functions to emit the expected “jump into scope of identifier with variably modified type” error,
  - all remaining functions to compile without diagnostics.
- Source-size signal:
  - 309 lines total, reflecting the hand-enumerated matrix of scope-entry cases.
