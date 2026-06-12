# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtin-bitops-1.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises GCC builtin semantics and optimizer lowering by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on main.

## Important APIs/Data Structures
Defined functions: main. Declared external or forward APIs: MAKE_FUNS, abort, exit, TEST. Macros shaping the test surface: BITSIZEOF_INT, BITSIZEOF_LONG, BITSIZEOF_LONG_LONG, MAKE_FUNS, NUMS16, NUMS32, NUMS64, N, and 1 more. Global state and fixtures: NUMS64, NUMS32, NUMS16. GCC builtin entry points referenced directly: __builtin_ffs, __builtin_clz, __builtin_ctz, __builtin_clrsb, __builtin_popcount, __builtin_parity, __builtin_ffsl, __builtin_clzl, and 10 more. Direct textual dependencies via `#include`: <limits.h>, <assert.h>.

## Control Flow
Execution starts in `main`. The function performs setup, runs the assertions inline, and exits or aborts on failure. Statement mix signals the shape of the scenario: if=43, else=10, for=9, return=7.

## Dependencies
It textually depends on <limits.h>, <assert.h>. It assumes external symbols such as MAKE_FUNS, abort, exit, TEST are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort. GCC-specific compiler support is required for __builtin_ffs, __builtin_clz, __builtin_ctz, __builtin_clrsb, __builtin_popcount, __builtin_parity, __builtin_ffsl, __builtin_clzl, and 10 more. Shared state is carried through globals including NUMS64, NUMS32, NUMS16.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The translation unit provides its own `main`, which is a direct build signal that it can run standalone inside the harness. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic. Calls to `exit(0)` are used as a pass path or as an early-out when a target cannot meaningfully exercise the scenario.
