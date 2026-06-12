# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/double-free-lto-1-a.c

## Purpose
This file is a GCC analyzer testsuite input focused on cross-translation-unit ownership tracking under LTO. It encodes the scenario through `test`, `main`. The expected signal is expressed through diagnostics such as `"double-'free' of 'ptr_.+'"`; `"calling 'calls_free' from 'test'"`.

## Important APIs/Data Structures
Defined functions: `test`, `main`. Notable called APIs/builtins: `calls_free`, `free`.

## Control Flow
The scenario is split across 2 defined functions, led by `test`, `main`. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
Includes: `stdlib.h`, `double-free-lto-1.h`. Quoted local/test headers are part of the file contract: `double-free-lto-1.h`. Execution context is constrained by directives such as `dg-do link`; `dg-require-effective-target lto`. Build behavior depends on explicit options: `"-flto"`. Peer translation units are injected by the harness via `double-free-lto-1-b.c`.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning`, `dg-message` directives. Cross-TU behavior is part of the contract: diagnostics depend on facts flowing between separately compiled sources at link/LTO time.

## Risks
Primary regression risk is loss of precision around double free/close, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-do: `link`. dg-require-effective-target: `lto`. dg-additional-options: `"-flto"`. dg-additional-sources: `double-free-lto-1-b.c`. dg-warning: `"double-'free' of 'ptr_.+'"`. dg-message: `"calling 'calls_free' from 'test'"`.
