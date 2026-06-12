# Research: sources/gcc/gcc/testsuite/gcc.dg/gnu23-typeof-1.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gnu23-typeof-1.c`. It exercises test __typeof__ propagation of noreturn function attributes with -std=gnu23: these are part of the type of a function pointer with GNU __typeof__, but not with C23 typeof. under `link` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `g`, `h`, `main`. Externally declared or prototype-only functions include `f`, `link_failure`; these act as placeholders for type checking, lowering, or unresolved-link tests rather than as implemented helpers here. Language-extension surfaces explicitly exercised here include `__typeof__`, `__typeof`, `_Noreturn`.

## Control Flow
Control flow is arranged to force the compiler to materialize the relevant types or calls while still making the link stage meaningful. The file intentionally leaves some declarations unresolved so that type propagation and reachability can be tested without adding unrelated implementation noise.

## Dependencies
Compiler configuration is part of the dependency surface: `-std=gnu23 -O2`. The file also depends on external declarations such as `f`, `link_failure`, which are used to make calls, type checks, or pragma clauses meaningful without defining full implementations here. At harness level it depends on the GCC C front end plus the DejaGnu testsuite machinery interpreting embedded `dg-*` directives.

## Integration Points
The file integrates into the GCC testsuite as a `link` case through embedded DejaGnu directives in the source itself.

## Risks
Dialect-conformance cases are sensitive to evolving GNU/C23 parsing rules and to decisions about whether legacy GNU behavior remains accepted, pedwarned, or rejected.

## Test/Build Signals
Primary signal: `link`. Key flags: `-std=gnu23 -O2`. The file relies mainly on successful compilation/execution under the specified options, with no extra line-local diagnostics beyond the source semantics.
