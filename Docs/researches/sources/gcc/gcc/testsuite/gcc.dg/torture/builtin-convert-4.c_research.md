# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-convert-4.c

## Purpose
Ensures `nearbyint` is not rewritten into a different rounding builtin when `-ftrapping-math` is enabled. The test protects exception-sensitive semantics.

## Important APIs/Data Structures
`TESTIT` emits calls to `__builtin_nearbyint`, `nearbyintf`, and `nearbyintl`, forwarding the results to an external `bar(long)`. The real oracle is a trio of `scan-tree-dump-times` directives over the `original` tree dump.

## Control Flow
`foo` calls the three builtin forms, `main` calls `foo`, and GCC produces the `original` tree dump. The test harness then verifies that each nearbyint spelling appears exactly once, implying the calls were preserved rather than rewritten away.

## Dependencies
The file depends on `-ftrapping-math`, `-fdump-tree-original`, `../builtins-config.h`, and DejaGnu scan directives.

## Integration Points
This is a dump-based optimizer regression around exception-preserving transformations. It guards a specific no-transform rule rather than numeric correctness.

## Risks
The check is syntactic and tied to dump formatting, so it is sensitive to how GCC prints builtin calls. It does not independently verify downstream code generation or runtime trapping behavior.

## Test/Build Signals
`dg-do compile` means compilation plus dump inspection is sufficient. Success requires one surviving `nearbyint`, `nearbyintf`, and `nearbyintl` call in the `original` dump.
