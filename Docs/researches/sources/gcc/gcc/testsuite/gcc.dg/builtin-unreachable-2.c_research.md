# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-unreachable-2.c

## Purpose
Verifies how `__builtin_unreachable` feeds diagnostics, CFG cleanup, and optimizer assumptions about impossible control-flow edges. File banner: Check that __builtin_unreachable() is a no-return function thus causing the dead call to foo() to be removed. The comparison is dead too, and should be removed.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_unreachable`. Locally defined functions that encode the testcase: `f`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes. Any path leading to `__builtin_unreachable` is deliberately marked impossible so optimizer and warning logic can prune the edge.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -fdump-tree-optimized -fdump-rtl-cse1`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_unreachable`. DejaGnu `dg-final` checks (`scan-tree-dump-not "foo" "optimized"`, `scan-rtl-dump-not "\\(if_then_else" "cse1"`) tie the testcase to a specific post-compilation artifact or optimization result.

## Risks
Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -fdump-tree-optimized -fdump-rtl-cse1`. Inline expectations record 0 warnings, 0 errors, 2 final scans, and 0 skip directives. 0 expected warning annotations, 0 expected error annotations, and 2 `dg-final` post-checks are embedded in the source.
