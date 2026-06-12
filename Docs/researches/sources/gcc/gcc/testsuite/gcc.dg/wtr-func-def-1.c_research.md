# Research: sources/gcc/gcc/testsuite/gcc.dg/wtr-func-def-1.c

## Purpose
This compile-only GCC testsuite case verifies `-Wtraditional` or related compatibility diagnostics, including the rule that system-header regions suppress those warnings. Test for -Wtraditional warnings on ISO C function definitions.

## Important APIs/Data Structures
- Named functions in the file include `f_void2`, `f_blank_p1`, `f_blank_p2`, `fsys1`, `fsys2`, `fsys3`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `f_void2` is a small harness helper for this file's regression scenario.
- `f_blank_p1` is a small harness helper for this file's regression scenario.
- `f_blank_p2` is a small harness helper for this file's regression scenario.
- `fsys1` is a small harness helper for this file's regression scenario.

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.

## Integration Points
- The test deliberately crosses from ordinary code into synthetic system-header line markers to confirm that `-Wtraditional` style diagnostics are suppressed in the right context.

## Risks
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-Wtraditional -std=gnu89" }`
- Inline expectation markers: warnings=15.
