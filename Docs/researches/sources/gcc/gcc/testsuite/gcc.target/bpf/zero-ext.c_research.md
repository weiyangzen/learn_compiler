# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/zero-ext.c

## Purpose
This compile-only regression test creates a minimal function shape and then uses assembler scans to pin down a specific backend lowering, instruction choice, or optimization outcome.

## Important APIs/Data Structures
- Defined functions/entry points: `foo_int, trigger_zext_hidi, trigger_zext_qidi`.
- Harness mode: `compile` with options `"-O2 -mcpu=v4"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-times=3, scan-assembler-not=3).

## Control Flow
The compiler mainly needs to lower `foo_int, trigger_zext_hidi, trigger_zext_qidi`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2 -mcpu=v4"`. Pass/fail is partly determined by dg-final assembler scans.
