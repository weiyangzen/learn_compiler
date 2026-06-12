# Research: sources/gcc/gcc/testsuite/gcc.dg/warn-strlen-no-nul.c

## Purpose
This compile-only GCC testsuite case targets a specific diagnostic path and verifies that GCC warns, suppresses, or xfails exactly where the test marks inline expectations. PR tree-optimization/86552 - missing warning for reading past the end

## Important APIs/Data Structures
- Named types include `A`, `B`.
- Key macros include `CONCAT`, `CAT`, `T`.
- Macro `T(...)` expands into many `test_<line>` helper functions, letting the file vary pointer arithmetic, bounds, or call operands without hand-writing each wrapper.
- Important file-scope state includes `v0`, `v1`, `s`.

## Control Flow
The dominant control pattern is many macro-expanded leaf helpers that call a library routine with different constant, conditional, or offset operands rather than one large algorithm.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Compiler features under test include `GCC attributes`.

## Integration Points
- Its integration point is GCC's diagnostic machinery: inline `dg-warning`/`dg-bogus` markers make the exact source location and warning class part of the contract.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-O2 -Wall -ftrack-macro-expansion=0" }`
- Inline expectation markers: warnings=98, messages=2.
