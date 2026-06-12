# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/core-attr-7.c

## Purpose
This target-specific regression test exists to test for BPF CO-RE __attribute__((preserve_access_index)) with accesses on LHS and both LHS and RHS of assignment. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_preserve_access_index`.
- Defined functions/entry points: `func, gimple_loop_error`.
- Declared tagged types: `struct other, struct inner_attr1, struct inner_noattr, union A_noattr, union A_attr, struct outer_noattr, struct inner_attr, struct outer_attr, and 3 more`.
- Harness mode: `compile` with options `"-O2 -dA -gbtf -mco-re -masm=normal"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-times=16).

## Control Flow
The compiler mainly needs to lower `func, gimple_loop_error`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_preserve_access_index.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2 -dA -gbtf -mco-re -masm=normal"`. Pass/fail is partly determined by dg-final assembler scans.
