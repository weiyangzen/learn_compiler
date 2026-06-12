# Research: sources/gcc/gcc/testsuite/gcc.dg/cleanup-1.c

## Purpose
Front-end validation matrix for `__attribute__((cleanup))`, checking accepted handler signatures, misuse cases, scope restrictions, and the exact diagnostic shape.

## Important APIs/Data Structures
Defined functions: `f1, f2, f3, f4, f5, f6, f7, f8, f9, test, t15`. Macro surface: `U, C`. The essential API is GCC's `__attribute__((cleanup(handler)))`, sometimes combined with `_Unwind_ForcedUnwind`, `signal`/`sigaction`, `sigaltstack`, or `__builtin_alloca` to stress unwinding paths.

## Control Flow
The `test` function declares a sequence of locals with different cleanup handlers. Semantic checking of each declaration is the entire point, and separate global/parameter declarations verify contexts where the attribute should be ignored.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-std=gnu17 -fpermissive -Wall", dg-message "note: declared here", dg-message "note: expected '\[^\n'\]*' but argument is of type '\[^\n'\]*'" "note: expected", dg-error "too many arguments", dg-warning "incompatible pointer type", dg-error "too few arguments", dg-warning "from pointer without a cast"`. Exception-focused variants depend on libunwind entry points, signal support, and `exceptions` effective-target coverage; several also skip HP-UX where required unwind flags are missing.

## Integration Points
Crosses the front end, gimplifier, EH lowering, and sometimes OS signal or unwinder ABIs. The cleanup handler itself is the observable integration point because it must execute at exactly the right unwinding boundary.

## Risks
These files target edge cases where cleanup semantics cross optimizers, EH edges, and OS signal unwinding. Risks include missed handler execution, wrong handler argument type, duplicate cleanup runs, or broken unwind metadata.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-std=gnu17 -fpermissive -Wall"`.
