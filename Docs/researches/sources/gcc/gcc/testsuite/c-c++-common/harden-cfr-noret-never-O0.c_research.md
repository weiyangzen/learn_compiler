# Research: sources/gcc/gcc/testsuite/c-c++-common/harden-cfr-noret-never-O0.c

## Purpose
This hardening regression covers control-flow redundancy or noreturn instrumentation defaults at `-O0`, using a focused source file to ensure the compiler honors the expected hardening policy without optimization assistance.

## Important APIs/Data Structures
- Compiler builtins visible in the source: `__builtin_trap`.

## Control Flow
The file relies mainly on top-level declarations and preprocessor checks rather than a multi-function program structure.

## Dependencies
- Direct includes: `"torture/harden-cfr-noret.c"`.
- Compilation flags pinned by the test: `-fharden-control-flow-redundancy -fhardcfr-check-noreturn-calls=never -O0 -fdump-tree-hardcfr -ffat-lto-objects`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Post-build inspection hooks scan generated artifacts using directives such as `scan-tree-dump-times`.
- Quoted includes tie this file to adjacent fixture headers or translation-unit fragments, so directory layout and include order are part of the test contract.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `compile`.
- Pinned build flags: `-fharden-control-flow-redundancy -fhardcfr-check-noreturn-calls=never -O0 -fdump-tree-hardcfr -ffat-lto-objects`.
- Artifact validation uses scan directives: `scan-tree-dump-times`.
