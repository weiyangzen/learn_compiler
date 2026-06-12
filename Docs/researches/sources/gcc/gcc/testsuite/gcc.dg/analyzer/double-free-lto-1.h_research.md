# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/double-free-lto-1.h

## Purpose
This file is a GCC analyzer testsuite input focused on cross-translation-unit ownership tracking under LTO. The file is mainly a compile/analyze regression probe rather than a warning-heavy negative test.

## Important APIs/Data Structures
Notable called APIs/builtins: `calls_free`.

## Control Flow
Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
The file is largely self-contained and depends mainly on the analyzer-aware testsuite harness.

## Integration Points
Cross-TU behavior is part of the contract: diagnostics depend on facts flowing between separately compiled sources at link/LTO time.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
The file carries few explicit DejaGnu directives; its main signal is that it must compile and analyze successfully.
