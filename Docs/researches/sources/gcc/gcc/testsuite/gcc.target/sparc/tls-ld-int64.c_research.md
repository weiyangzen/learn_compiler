# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/tls-ld-int64.c

## Purpose
This SPARC TLS test verifies local-dynamic thread-local accesses for a specific integer width and signedness, including both value-preserving loads/stores and the expected relocation-assisted code sequence.

## Important APIs/Data Structures
Functions under test: `sum`, `set`. Target intrinsics/macros: `_attribute__()`. State carriers/global data: `var1 = i;`, `var2 = i;`. Headers or helper sources: `stdint.h`.

## Control Flow
The test exposes small accessor functions: one or more readers load thread-local variables, widen them when required, and sum the results; a setter writes both TLS objects. There is no complex branching because the interesting behavior is the emitted TLS address materialization and load/store opcode choice.

## Dependencies
Source-level dependencies: `stdint.h`. Effective-target requirements: `lp64`. Additional DejaGnu option sets: `tls`. Key compiler options: `-O2 -fPIC`.

## Integration Points
Harness mode: `compile `. Integration point: the file relies on the SPARC TLS lowering path, `tls` DejaGnu option set, and ABI-specific relocation names such as `tldo_add` plus calls to `__tls_get_addr`.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
`__tls_get_addr` must appear 2 time(s). `ldx\t\[^\n\]*tldo_add` must appear 2 time(s). `stx\t\[^\n\]*tldo_add` must appear 2 time(s). Primary build flags: `-O2 -fPIC`. Target gating: `lp64`.
