# Research: sources/gcc/gcc/testsuite/gcc.dg/transparent-union-1.c

## Purpose
This file is a GCC testsuite front-end diagnostics regression for `transparent-union-1.c`. DejaGnu treats it as a `compile` testcase, with the contract encoded in inline `dg-*` directives. Top-of-file notes describe intent such as PR c/20043. It focuses on how `transparent_union` affects overload-like argument matching, qualifiers, and diagnostic wording for incompatible pointer arguments. The visible entrypoints or helper routines are f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, and 5 more. Scenario-shaping compiler options include -fpermissive -std=gnu99.

## Important APIs/data structures
- Functions declared or defined in the file: f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, and 3 more.
- `extern` contracts relied on from the harness, libc, or companion translation units: f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, and 2 more.
- File-scope objects or declaration anchors: i, l.
- GCC attributes that materially shape the testcase: transparent_union.

## Control flow
Execution pressure flows through f0, f1, f2, f3, f4, f5, f6, f7, and 7 more. Visible statement structure includes 1 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations.

## Dependencies
Attribute parsing and propagation matter via transparent_union. The file expects companion definitions from the harness, runtime, or libc for f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, and 2 more. Compiler configuration dependencies are selected with -fpermissive -std=gnu99. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fpermissive -std=gnu99. `dg-warning` contributes passing argument 1 of 'f0' from incompatible pointer type, passing argument 1 of 'f1' from incompatible pointer type, passing argument 1 of 'f2' from incompatible pointer type, passing argument 1 of 'f3' from incompatible pointer type, passing argument 1 of 'f4' from incompatible pointer type, and 5 more. `dg-message` contributes note: expected '\[^\n'\]*' but argument is of type '\[^\n'\]*'" "note: expected" { target *-*-*. The path `sources/gcc/gcc/testsuite/gcc.dg/transparent-union-1.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
The contract depends on exact diagnostic behavior, so wording, location, or qualifier-printing changes can break the test without changing semantics. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the historical corner case that the reduced reproducer preserves.

## Test/build signals
Build/test signal summary: 85 source lines, 2349 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 10 `dg-warning` marker(s), 1 `dg-message` marker(s), attribute coverage, diagnostic coverage.
