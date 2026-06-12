# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-unreachable-7.c

## Purpose
Verifies how `__builtin_unreachable` feeds diagnostics, CFG cleanup, and optimizer assumptions about impossible control-flow edges. File banner: Fab should still able to remove the conditional but leave the bb there.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_unreachable`. Locally defined functions that encode the testcase: `foo`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes. Any path leading to `__builtin_unreachable` is deliberately marked impossible so optimizer and warning logic can prune the edge.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -fdump-tree-optimized -fno-tree-dominator-opts -fno-tree-vrp`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_unreachable`. DejaGnu `dg-final` checks (`scan-tree-dump-times "lab:" 1 "optimized"`, `scan-tree-dump-times "__builtin_unreachable" 1 "optimized"`, `scan-tree-dump-not "if " "optimized"`) tie the testcase to a specific post-compilation artifact or optimization result.

## Risks
Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -fdump-tree-optimized -fno-tree-dominator-opts -fno-tree-vrp`. Inline expectations record 0 warnings, 0 errors, 3 final scans, and 0 skip directives. 0 expected warning annotations, 0 expected error annotations, and 3 `dg-final` post-checks are embedded in the source.
