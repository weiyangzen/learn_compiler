# Research: sources/gcc/gcc/testsuite/gcc.dg/cleanup-7.c

## Purpose
Runtime regression for `cleanup` attribute semantics on ordinary scope exits, covering handler execution, passed value contents, block exits, and nested-scope lookup.

## Important APIs/Data Structures
Defined functions: `main, xyzzy`. External contracts used by the test: `void exit(int), void abort(void)`. The essential API is GCC's `__attribute__((cleanup(handler)))`, sometimes combined with `_Unwind_ForcedUnwind`, `signal`/`sigaction`, `sigaltstack`, or `__builtin_alloca` to stress unwinding paths.

## Control Flow
Execution enters a scope with a cleanup-decorated local, exits via return, loop break, or nested function scope resolution, and relies on the handler to update state or terminate the process. Failure to run the handler reaches `abort`.

## Dependencies
Primary DejaGnu controls: `dg-do run, dg-options ""`. Exception-focused variants depend on libunwind entry points, signal support, and `exceptions` effective-target coverage; several also skip HP-UX where required unwind flags are missing.

## Integration Points
Crosses the front end, gimplifier, EH lowering, and sometimes OS signal or unwinder ABIs. The cleanup handler itself is the observable integration point because it must execute at exactly the right unwinding boundary.

## Risks
These files target edge cases where cleanup semantics cross optimizers, EH edges, and OS signal unwinding. Risks include missed handler execution, wrong handler argument type, duplicate cleanup runs, or broken unwind metadata.

## Test/Build Signals
Runs as an executable test. Key options: `dg-options ""`. Passing usually means the cleanup handler exits successfully before control can reach the trailing `abort`.
