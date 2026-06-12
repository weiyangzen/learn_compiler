# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/memset-4.c

## Purpose
This target-specific regression test exists to test that inline memset expansion properly duplicates the byte value across the bytes to fill for non-const value. PR target/122139. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_memset`.
- Defined functions/entry points: `c`.
- Local macros used to shape the test: `SIZE`.
- Harness mode: `compile` with options `"-O1 -masm=normal"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=1, scan-assembler-times=3).

## Control Flow
The compiler mainly needs to lower `c`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_memset.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O1 -masm=normal"`. Pass/fail is partly determined by dg-final assembler scans.
