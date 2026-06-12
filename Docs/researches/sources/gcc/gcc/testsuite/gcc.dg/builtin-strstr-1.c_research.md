# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-strstr-1.c

## Purpose
Checks `strstr` builtin recognition and optimization so GCC can fold or inline searches without changing observable behavior. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_strchr`, `__builtin_strstr`. Locally defined functions that encode the testcase: `foo`, `bar`, `baz`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -fdump-tree-optimized`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_strchr`, `__builtin_strstr`. DejaGnu `dg-final` checks (`scan-tree-dump-not "link_error" "optimized"`, `scan-tree-dump-not "__builtin_strstr" "optimized"`, `scan-tree-dump-times "return p_\[0-9]*.D.;" 1 "optimized"`, `scan-tree-dump-times "__builtin_strchr" 1 "optimized"`) tie the testcase to a specific post-compilation artifact or optimization result.

## Risks
Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -fdump-tree-optimized`. Inline expectations record 0 warnings, 0 errors, 4 final scans, and 0 skip directives. 0 expected warning annotations, 0 expected error annotations, and 4 `dg-final` post-checks are embedded in the source.
