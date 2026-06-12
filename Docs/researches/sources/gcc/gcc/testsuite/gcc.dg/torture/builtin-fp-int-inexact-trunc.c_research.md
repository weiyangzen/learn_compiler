# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-fp-int-inexact-trunc.c

## Purpose
Ensures `-fno-fp-int-builtin-inexact` prevents GCC from optimizing away a `__builtin_trunc` call. The concern is preserving operations whose evaluation semantics matter for floating-point exceptions.

## Important APIs/Data Structures
There is one function, `x(double y)`, that returns `__builtin_trunc(y)`. The real oracle is in the DejaGnu `scan-tree-dump` directive, which checks the original tree dump for the builtin call text.

## Control Flow
The source is compile-only. GCC parses `x`, produces an `original` tree dump, and the test harness scans that dump to confirm the `__builtin_trunc` call remains present.

## Dependencies
The file depends on `-fno-fp-int-builtin-inexact`, `-fdump-tree-original`, the tree-dump infrastructure, and the DejaGnu `scan-tree-dump` finalizer.

## Integration Points
This test covers an optimizer gate rather than runtime math behavior. It integrates directly with GCC’s dump-based regression style for checking whether a transformation was blocked.

## Risks
The test is intentionally narrow: it checks only `trunc` and only the syntactic presence of the call in the `original` dump. Later optimization stages could still mis-handle the operation without tripping this exact oracle.

## Test/Build Signals
`dg-do compile` means compilation and dump generation are the only required phases. Success requires the final `scan-tree-dump "__builtin_trunc" "original"` check to match.
