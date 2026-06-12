# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/chk.h

## Purpose
This header defines the macro surface used by the execute-side builtin tests. Its purpose is to force calls through checked `__builtin___*` entry points so the surrounding runtime probes can validate fortified builtin macro rewriting and object-size instrumentation.

## Important APIs/Data Structures
Macros shaping the test surface: os, memcpy, mempcpy, memmove, memset, strcpy, stpcpy, strcat, and 21 more. GCC builtin entry points referenced directly: __builtin_object_size, __builtin___memcpy_chk, __builtin___mempcpy_chk, __builtin___memmove_chk, __builtin___memset_chk, __builtin___strcpy_chk, __builtin___stpcpy_chk, __builtin___strcat_chk, and 20 more.

## Control Flow
There is no runtime control flow in this header. Its effect is purely preprocessor-driven: downstream tests include it, then ordinary libc spellings are rewritten into checked builtin calls.

## Dependencies
Runtime behavior also depends on library-style calls to memcpy, memmove, mempcpy, memset, sprintf, strcpy, strncpy, strcat, and 3 more. GCC-specific compiler support is required for __builtin_object_size, __builtin___memcpy_chk, __builtin___mempcpy_chk, __builtin___memmove_chk, __builtin___memset_chk, __builtin___strcpy_chk, __builtin___stpcpy_chk, __builtin___strcat_chk, and 20 more.

## Integration Points
The header integrates by redefining call spellings before the test body is parsed, which changes both compile-time folding opportunities and the linked runtime entry points. The source also contains target- or relocation-model-specific conditionals, so some expectations vary by backend and code model.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage; volatile guards are being used to block constant propagation, so over-aggressive optimization would change the intended signal.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior.
