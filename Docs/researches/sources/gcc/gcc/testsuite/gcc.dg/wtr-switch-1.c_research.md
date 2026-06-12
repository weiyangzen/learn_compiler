# Research: sources/gcc/gcc/testsuite/gcc.dg/wtr-switch-1.c

## Purpose
This compile-only GCC testsuite case verifies `-Wtraditional` or related compatibility diagnostics, including the rule that system-header regions suppress those warnings. Test for -Wtraditional warnings on switch operands of type long.

## Important APIs/Data Structures
- The file relies more on directives, declarations, or macro expansion than on a large named function surface.

## Control Flow
`switch` statements are used to pin constant cases to specific diagnostics or CFG shapes.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.

## Integration Points
- The test deliberately crosses from ordinary code into synthetic system-header line markers to confirm that `-Wtraditional` style diagnostics are suppressed in the right context.

## Risks
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-Wno-old-style-definition -Wtraditional" }`
- Inline expectation markers: warnings=1.
