# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/atomic-op-3.c

## Purpose
This target-specific regression test exists to test that atomic insns are properly disabled with -mno-v3-atomics. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__atomic_add_fetch, __atomic_and_fetch, __atomic_nand_fetch, __atomic_or_fetch, __atomic_xor_fetch`.
- Defined functions/entry points: `test_atomic_add, test_atomic_sub, test_atomic_and, test_atomic_nand, test_atomic_or, test_atomic_xor`.
- Harness mode: `compile` with options `"-mno-v3-atomics -O2 -masm=normal"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-not=6).

## Control Flow
The compiler mainly needs to lower `test_atomic_add, test_atomic_sub, test_atomic_and, test_atomic_nand, test_atomic_or, test_atomic_xor`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __atomic_add_fetch, __atomic_and_fetch, __atomic_nand_fetch, __atomic_or_fetch, __atomic_xor_fetch.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-mno-v3-atomics -O2 -masm=normal"`. Pass/fail is partly determined by dg-final assembler scans.
