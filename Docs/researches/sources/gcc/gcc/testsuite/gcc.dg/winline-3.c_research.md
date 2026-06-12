# Research: sources/gcc/gcc/testsuite/gcc.dg/winline-3.c

## Purpose
This compile-only GCC testsuite case drives inliner heuristics and `-Winline` messaging under explicit optimization and parameter settings.

## Important APIs/Data Structures
- Named functions in the file include `t`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `t` is a small harness helper for this file's regression scenario.

## Control Flow
The file is essentially a single straight-line harness with just enough branching to trigger the intended compile-time or run-time effect.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.

## Integration Points
- It integrates with the inliner and optimization parameters, and several cases also inspect optimization remarks or call-site notes emitted by the compiler.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-Winline -O2 --param max-inline-insns-single=1 --param inline-min-speedup=100 -fgnu89-inline" }`
- Inline expectation markers: warnings=1, messages=1.
