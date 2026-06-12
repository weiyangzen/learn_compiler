# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-unreachable-1.c

## Purpose
Verifies how `__builtin_unreachable` feeds diagnostics, CFG cleanup, and optimizer assumptions about impossible control-flow edges. File banner: Check that __builtin_unreachable() prevents the 'control reaches end of non-void function' diagnostic.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_unreachable`. Locally defined functions that encode the testcase: `f`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Any path leading to `__builtin_unreachable` is deliberately marked impossible so optimizer and warning logic can prune the edge.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -Wreturn-type`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_unreachable`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -Wreturn-type`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
