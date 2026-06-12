# Research: sources/gcc/gcc/testsuite/gcc.dg/transparent-union-2.c

## Purpose
This file is a GCC testsuite front-end diagnostics regression for `transparent-union-2.c`. DejaGnu treats it as a `compile` testcase, with the contract encoded in inline `dg-*` directives. Top-of-file notes describe intent such as PR c/20043. It focuses on how `transparent_union` affects overload-like argument matching, qualifiers, and diagnostic wording for incompatible pointer arguments. The visible entrypoints or helper routines are f0, f1, f2, f3. Scenario-shaping compiler options include -std=gnu99.

## Important APIs/data structures
- Functions declared or defined in the file: f0, f1, f2, f3.
- `extern` contracts relied on from the harness, libc, or companion translation units: f0, f1, f2, f3.
- GCC attributes that materially shape the testcase: transparent_union.

## Control flow
Execution pressure flows through f0, f1, f2, f3. Statement-level control flow is intentionally shallow and mainly exists to expose one optimizer or diagnostic pattern.

## Dependencies
Attribute parsing and propagation matter via transparent_union. The file expects companion definitions from the harness, runtime, or libc for f0, f1, f2, f3. Compiler configuration dependencies are selected with -std=gnu99. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu99. `dg-error` contributes conflicting types. `dg-message` contributes note: previous declaration. The path `sources/gcc/gcc/testsuite/gcc.dg/transparent-union-2.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
The contract depends on exact diagnostic behavior, so wording, location, or qualifier-printing changes can break the test without changing semantics. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the historical corner case that the reduced reproducer preserves.

## Test/build signals
Build/test signal summary: 18 source lines, 709 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 4 `dg-error` marker(s), 4 `dg-message` marker(s), attribute coverage, diagnostic coverage.
