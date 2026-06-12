# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/c23-stdarg-split-1b.c

## Purpose
This file is an isolated GCC torture test for `c23-stdarg-split-1b.c`. It encodes one regression or semantics check in a minimal translation unit so optimizer and backend changes are forced through a small, auditable example.

## Important APIs/Data Structures
Important APIs and data structures are `f`, `g`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `h7`, `s`. The file is usually self-contained and avoids unrelated helpers. Functions: `f`, `g`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `h7`. Types/aggregates: `s`.

## Control Flow
Control flow is intentionally short and direct: set up the relevant values, execute the operation or pattern under test, and report divergence via a return code, `abort`, or dump scan.

## Dependencies
Direct includes: `stdarg.h`.

## Integration Points
Integration points are the DejaGnu directives in the comment header, any target-specific options or effective-target predicates, and the GCC optimization pass or code generator behavior that the source pattern is meant to trigger. Relevant DejaGnu hooks include `dg-do compile `, `dg-options "-std=c23 -pedantic-errors" `, `dg-warning "'va_start' macro used with additional arguments other than identifier of the last named argument" `.

## Risks
The main risks are silent optimizer regressions, target-specific lowering differences, and brittle assumptions in dump-text or assembler-text matching if the test observes generated code rather than runtime behavior.

## Test/Build Signals
This file is exercised in `compile` mode. Test/build signals come from the `dg-do` mode, selected command-line options, and whichever oracle the file uses: runtime checks, assembler scans, tree dumps, or link-time success.
