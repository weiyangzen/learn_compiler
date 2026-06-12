# Research: sources/gcc/gcc/testsuite/gcc.dg/wtr-int-type-1.c

## Purpose
This compile-only GCC testsuite case verifies `-Wtraditional` or related compatibility diagnostics, including the rule that system-header regions suppress those warnings. Test for -Wtraditional warnings on integer constant types.

## Important APIs/Data Structures
- Named functions in the file include `testfunc`, `testfunc2`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `testfunc` is a small harness helper for this file's regression scenario.
- `testfunc2` is a small harness helper for this file's regression scenario.

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-warning "this decimal constant would be unsigned in ISO C90" "ISO C90" { target *-*-* } .-1 }`.

## Integration Points
- The test deliberately crosses from ordinary code into synthetic system-header line markers to confirm that `-Wtraditional` style diagnostics are suppressed in the right context.

## Risks
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-std=c99 -Wtraditional" }`
- Inline expectation markers: warnings=2.
