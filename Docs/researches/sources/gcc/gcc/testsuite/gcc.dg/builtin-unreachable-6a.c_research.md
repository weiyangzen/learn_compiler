# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-unreachable-6a.c

## Purpose
Verifies how `__builtin_unreachable` feeds diagnostics, CFG cleanup, and optimizer assumptions about impossible control-flow edges. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_unreachable`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes. Any path leading to `__builtin_unreachable` is deliberately marked impossible so optimizer and warning logic can prune the edge.

## Dependencies
Source-level dependencies are `"builtin-unreachable-6.c"`. DejaGnu drives it with option sets such as `-O2 -fdump-tree-optimized`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_unreachable`. DejaGnu `dg-final` checks (`scan-tree-dump-times "lab:" 1 "optimized"`, `scan-tree-dump-not "__builtin_unreachable" "optimized"`) tie the testcase to a specific post-compilation artifact or optimization result.

## Risks
Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -fdump-tree-optimized`. Inline expectations record 0 warnings, 0 errors, 2 final scans, and 0 skip directives. 0 expected warning annotations, 0 expected error annotations, and 2 `dg-final` post-checks are embedded in the source.
