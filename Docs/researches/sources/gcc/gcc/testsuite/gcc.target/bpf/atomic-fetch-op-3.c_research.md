# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/atomic-fetch-op-3.c

## Purpose
This target-specific regression test exists to test atomic-fetch-op instructions are disabled with -mno-v3-atomics. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__atomic_fetch_add, __atomic_fetch_sub, __atomic_fetch_and, __atomic_fetch_nand, __atomic_fetch_or, __atomic_fetch_xor`.
- Defined functions/entry points: `test_atomic_fetch_add, test_atomic_fetch_sub, test_atomic_fetch_and, test_atomic_fetch_nand, test_atomic_fetch_or, test_atomic_fetch_xor`.
- Harness mode: `compile` with options `"-mno-v3-atomics -O2 -masm=normal"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-not=6).

## Control Flow
The compiler mainly needs to lower `test_atomic_fetch_add, test_atomic_fetch_sub, test_atomic_fetch_and, test_atomic_fetch_nand, test_atomic_fetch_or, test_atomic_fetch_xor`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __atomic_fetch_add, __atomic_fetch_sub, __atomic_fetch_and, __atomic_fetch_nand, __atomic_fetch_or, and 1 more.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-mno-v3-atomics -O2 -masm=normal"`. Pass/fail is partly determined by dg-final assembler scans.
