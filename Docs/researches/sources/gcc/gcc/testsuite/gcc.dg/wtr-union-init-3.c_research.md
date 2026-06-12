# Research: sources/gcc/gcc/testsuite/gcc.dg/wtr-union-init-3.c

## Purpose
This compile-only GCC testsuite case verifies `-Wtraditional` or related compatibility diagnostics, including the rule that system-header regions suppress those warnings. Test for -Wtraditional warnings on union initialization.

## Important APIs/Data Structures
- Named types include `bar`, `baz`, `baz2`, `foo`, `foo2`.
- Named functions in the file include `testfunc`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `testfunc` is a small harness helper for this file's regression scenario.

## Control Flow
The file is essentially a single straight-line harness with just enough branching to trigger the intended compile-time or run-time effect.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.

## Integration Points
- The test deliberately crosses from ordinary code into synthetic system-header line markers to confirm that `-Wtraditional` style diagnostics are suppressed in the right context.

## Risks
- The file carries explicit `xfail` expectations, which means some outcomes are known target- or pass-specific weak spots rather than universally stable behavior.
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-Wtraditional" }`
- Inline expectation markers: warnings=3, bogus=2.
