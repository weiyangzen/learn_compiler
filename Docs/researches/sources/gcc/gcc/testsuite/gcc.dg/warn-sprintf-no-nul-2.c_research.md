# Research: sources/gcc/gcc/testsuite/gcc.dg/warn-sprintf-no-nul-2.c

## Purpose
This compile-only GCC testsuite case targets a specific diagnostic path and verifies that GCC warns, suppresses, or xfails exactly where the test marks inline expectations. PR tree-optimization/87756 - missing unterminated argument warning

## Important APIs/Data Structures
- Key macros include `D`, `T`.
- Macro `T(...)` expands into many `test_<line>` helper functions, letting the file vary pointer arithmetic, bounds, or call operands without hand-writing each wrapper.
- `test_sprintf_s` is a small harness helper for this file's regression scenario.
- Important file-scope state includes `cnul`, `cnonul`, `str3`.

## Control Flow
The dominant control pattern is many macro-expanded leaf helpers that call a library routine with different constant, conditional, or offset operands rather than one large algorithm.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.

## Integration Points
- Its integration point is GCC's diagnostic machinery: inline `dg-warning`/`dg-bogus` markers make the exact source location and warning class part of the contract.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-O2 -Wall -ftrack-macro-expansion=0" }`
- Inline expectation markers: warnings=15.
