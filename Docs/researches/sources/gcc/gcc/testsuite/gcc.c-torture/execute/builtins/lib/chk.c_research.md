# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/lib/chk.c

## Purpose
This file is a support translation unit for the GCC `gcc.c-torture/execute` harness. It supplies helper code that lets companion tests validate support-library implementations that stand in for libc or fortified entry points without relying on the host libc implementation. The active code path is centered on __chk_fail, memcpy, __memcpy_chk, mempcpy, __mempcpy_chk, memmove, __memmove_chk, memset, and 19 more.

## Important APIs/Data Structures
Defined functions: __chk_fail, memcpy, __memcpy_chk, mempcpy, __mempcpy_chk, memmove, __memmove_chk, memset, and 19 more. Declared external or forward APIs: abort, strlen, vsprintf, memcpy, mempcpy, memmove, memset, strcpy, and 7 more. Macros shaping the test surface: ALIGNMENT. Global state and fixtures: inside_main. GCC builtin entry points referenced directly: __builtin_longjmp. Compiler attributes influencing layout or optimization: aligned (ALIGNMENT, noreturn, alias ("__sprintf_chk", alias ("__vsprintf_chk", alias ("__snprintf_chk", alias ("__vsnprintf_chk". Direct textual dependencies via `#include`: <stdarg.h>, <sys/types.h>.

## Control Flow
This translation unit has no standalone entry point. Control reaches it through exported helper functions or by directly including the file into another listed source. Local call relationships include `__memcpy_chk` -> __chk_fail, memcpy; `__mempcpy_chk` -> __chk_fail, mempcpy; `__memmove_chk` -> __chk_fail, memmove; `__memset_chk` -> __chk_fail, memset; `__strcpy_chk` -> __chk_fail, strcpy; `__stpcpy_chk` -> __chk_fail, stpcpy. Statement mix signals the shape of the scenario: if=62, else=6, for=2, while=14, case=1, return=27.

## Dependencies
It textually depends on <stdarg.h>, <sys/types.h>. It assumes external symbols such as abort, strlen, vsprintf, memcpy, mempcpy, memmove, memset, strcpy, and 7 more are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort, memcpy, memmove, mempcpy, memset, strcpy, strlen, strncpy, and 4 more. GCC-specific compiler support is required for __builtin_longjmp. Shared state is carried through globals including inside_main.

## Integration Points
The file integrates as a helper object for sibling tests, either by being compiled alongside them or by being textually included. Several behaviors are intentionally optimization-sensitive and expect different lowering when `__OPTIMIZE__` is defined.

## Risks
Key risks include alignment expectations are ABI-sensitive and can break on targets with unusual maximum alignment; stack layout and nonlocal control flow make optimizer and calling-convention interactions more fragile; the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage; volatile guards are being used to block constant propagation, so over-aggressive optimization would change the intended signal.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. This is support-only code and is meaningful only when linked or included with a companion execute test. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
