# Research: sources/gcc/gcc/testsuite/gcc.dg/warn-nsstring.c

## Purpose
This compile-only GCC testsuite case targets a specific diagnostic path and verifies that GCC warns, suppresses, or xfails exactly where the test marks inline expectations. Check that the NSString format extension is rejected in c.

## Important APIs/Data Structures
- The file relies more on directives, declarations, or macro expansion than on a large named function surface.

## Control Flow
The file is essentially a single straight-line harness with just enough branching to trigger the intended compile-time or run-time effect.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Compiler features under test include `GCC attributes`.

## Integration Points
- Its integration point is GCC's diagnostic machinery: inline `dg-warning`/`dg-bogus` markers make the exact source location and warning class part of the contract.

## Risks
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-Wformat" }`
- Inline expectation markers: warnings=2.
