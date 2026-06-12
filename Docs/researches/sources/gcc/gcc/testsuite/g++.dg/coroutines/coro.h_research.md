# Research: sources/gcc/gcc/testsuite/g++.dg/coroutines/coro.h

## Purpose
This file contributes GCC testsuite coverage for C++ coroutine lowering and library-model behavior. It belongs to the `coro` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `Fragments (with short-cuts) to mimic enough of the library header to`. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: coroutine_handle, from_address, bool, done, operator, resume, and 6 more.
- Declared routine surface: bool, __builtin_coro_done, __builtin_coro_resume, __builtin_coro_destroy, __builtin_coro_promise, __alignof.
- Key types and data carriers: coroutine_traits, suspend_always, suspend_never, _Promise.
- Preprocessor fixtures: __TESTSUITE_CORO_H_n4835, PRINT, PRINTF.

## Control flow
Execution starts from coroutine_handle, from_address, bool, done, operator, resume, and 6 more when the harness compiles, runs, or imports this file. Visible control constructs include 2 if, 3 for, 11 return.

## Dependencies
Direct includes: <coroutine>, <experimental/coroutine>, <cstdlib>, <utility>, <stdio.h>. Forward or external APIs referenced in this file: bool, __builtin_coro_done, __builtin_coro_resume, __builtin_coro_destroy, __builtin_coro_promise, __alignof. Compiler builtins referenced directly: __builtin_coro_done, __builtin_coro_resume, __builtin_coro_destroy, __builtin_coro_promise. Library/runtime calls visible in the source: abort, printf.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/coroutines` or by matching declarations expected by generated companion sources.

## Risks
Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 143 source lines, 12 function bodies.
