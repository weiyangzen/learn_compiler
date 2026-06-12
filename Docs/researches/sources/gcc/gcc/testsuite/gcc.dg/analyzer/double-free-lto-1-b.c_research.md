# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/double-free-lto-1-b.c

## Purpose
This file is a GCC analyzer testsuite input focused on cross-translation-unit ownership tracking under LTO. It encodes the scenario through `calls_free`. The file is mainly a compile/analyze regression probe rather than a warning-heavy negative test.

## Important APIs/Data Structures
Defined functions: `calls_free`. Notable called APIs/builtins: `free`.

## Control Flow
One defined entry point (`calls_free`) carries the entire scenario. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
Includes: `stdlib.h`, `double-free-lto-1.h`. Quoted local/test headers are part of the file contract: `double-free-lto-1.h`.

## Integration Points
Cross-TU behavior is part of the contract: diagnostics depend on facts flowing between separately compiled sources at link/LTO time.

## Risks
Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
The file carries few explicit DejaGnu directives; its main signal is that it must compile and analyze successfully.
