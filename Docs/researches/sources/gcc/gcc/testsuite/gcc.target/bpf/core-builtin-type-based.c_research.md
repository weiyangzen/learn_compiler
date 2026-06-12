# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/core-builtin-type-based.c

## Purpose
This compile-only regression test creates a minimal function shape and then uses assembler scans to pin down a specific backend lowering, instruction choice, or optimization outcome.

## Important APIs/Data Structures
- Defined functions/entry points: `foo`.
- Declared tagged types: `struct my_struct, struct my_complex_struct, union my_union, enum my_enum`.
- Included dependencies: `"core-support.h"`.
- Harness mode: `compile` with options `"-O0 -dA -gbtf -mco-re -masm=normal"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-times=5).

## Control Flow
The compiler mainly needs to lower `foo`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. Local/source dependencies visible in the file are "core-support.h". Most semantic weight is carried by locally declared scalar/vector aliases and struct/enum types rather than by external libraries.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O0 -dA -gbtf -mco-re -masm=normal"`. Pass/fail is partly determined by dg-final assembler scans.
