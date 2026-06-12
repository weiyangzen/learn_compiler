# Research: sources/gcc/gcc/testsuite/g++.dg/coroutines/coro1-allocators.h

## Purpose
This file contributes GCC testsuite coverage for C++ coroutine lowering and library-model behavior. It belongs to the `coro1-allocators` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `Include <coroutine> or the equivalent.`. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: handle, ~coro1, await_ready, await_suspend, await_resume, ~suspend_never_prt, and 10 more.
- Declared routine surface: new, delete, from_promise, malloc, coro1.
- Key types and data carriers: nothrow_t, coro1, suspend_never_prt, suspend_always_prt, promise_type, size_t.
- Preprocessor fixtures: BAD_GROOAF_STATIC.

## Control flow
Execution starts from handle, ~coro1, await_ready, await_suspend, await_resume, ~suspend_never_prt, and 10 more when the harness compiles, runs, or imports this file. Visible control constructs include 3 if, 1 for, 15 return. Coroutine helpers concentrate control in promise allocation hooks, suspend points, and handle lifetime management, so sequencing around allocation failure and final destruction is the key behavioral path.

## Dependencies
Direct includes: "coro.h", <new>. Forward or external APIs referenced in this file: new, delete, from_promise, malloc, coro1. Library/runtime calls visible in the source: delete, malloc, new.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/coroutines` or by matching declarations expected by generated companion sources.

## Risks
The largest risk is regression-test brittleness: small changes in diagnostics, target gating, or helper declarations can invalidate expectations without changing the broad feature intent.

## Test/build signals
Build/test signals visible in the file: 187 source lines, 16 function bodies.
