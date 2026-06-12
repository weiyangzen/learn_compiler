# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-loop-g_error.c

## Purpose
Reduced from glib, which has a g_error macro with this infinite Make sure we provide a readable warning for this case. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- The file is structurally simple and mostly exists to keep the analyzer stable on a narrow syntax/control-flow shape.

## Control flow
- No function bodies were parsed; the file is effectively a compile-only shape test.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Preserves provenance from an upstream real-world code fragment, which makes it an integration guard for analyzer behavior on imported patterns

## Risks
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Path/event notes: `5: infinite loop`, `in expansion of macro 'g_error'`
