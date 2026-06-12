# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/tls-return-1.c

## Purpose
This file is a GCC testsuite thread-local storage regression for `tls-return-1.c`. It is driven by DejaGnu as a `compile` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as PR tree-optimization/124099. It focuses on thread-local storage model selection, per-thread object identity, initialization, and reload behavior across compile and runtime boundaries. The visible entrypoints or helper routines are g.

## Important APIs/data structures
- Functions declared or defined in the file: g.
- Struct types carrying optimizer-visible layout: s1.
- File-scope objects or declaration anchors: t.
- Thread-local objects under test: struct.

## Control flow
Execution pressure flows through g. Visible statement structure includes 1 `return`.

## Dependencies
Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes compile. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/tls-return-1.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 12 source lines, 163 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s).
