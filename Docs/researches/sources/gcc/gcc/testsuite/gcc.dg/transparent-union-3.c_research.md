# Research: sources/gcc/gcc/testsuite/gcc.dg/transparent-union-3.c

## Purpose
This file is a GCC testsuite front-end diagnostics regression for `transparent-union-3.c`. DejaGnu treats it as a `compile` testcase, with the contract encoded in inline `dg-*` directives. It focuses on how `transparent_union` affects overload-like argument matching, qualifiers, and diagnostic wording for incompatible pointer arguments.

## Important APIs/data structures
- Union types present in the reproducer: ue2, ui2, u2.
- Enum types present in the testcase: e.
- File-scope objects or declaration anchors: A.
- GCC attributes that materially shape the testcase: __transparent_union__.

## Control flow
Visible statement structure includes 1 `for`.

## Dependencies
Attribute parsing and propagation matter via __transparent_union__. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-do` contributes compile. `dg-warning` contributes declaration does not declare anything" "not anything, union cannot be made transparent" "cannot" { target *-*-*, declaration does not declare anything" "no anything, union cannot be made transparent" "" { target *-*-*. The path `sources/gcc/gcc/testsuite/gcc.dg/transparent-union-3.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
The contract depends on exact diagnostic behavior, so wording, location, or qualifier-printing changes can break the test without changing semantics. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the historical corner case that the reduced reproducer preserves.

## Test/build signals
Build/test signal summary: 22 source lines, 1369 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 10 `dg-warning` marker(s), attribute coverage, diagnostic coverage.
