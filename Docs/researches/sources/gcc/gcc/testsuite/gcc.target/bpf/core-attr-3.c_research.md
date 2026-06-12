# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/core-attr-3.c

## Purpose
This target-specific regression test exists to test for __attribute__((preserve_access_index)) for BPF CO-RE support for nested structure. Note that even though struct O lacks the attribute, when accessed as a member of another attributed type, CO-RE relocations should still be generated. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `func`.
- Declared tagged types: `struct O, struct S`.
- Harness mode: `compile` with options `"-O0 -dA -gbtf -mco-re -masm=normal"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-times=3).

## Control Flow
The compiler mainly needs to lower `func`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. Most semantic weight is carried by locally declared scalar/vector aliases and struct/enum types rather than by external libraries.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O0 -dA -gbtf -mco-re -masm=normal"`. Pass/fail is partly determined by dg-final assembler scans.
