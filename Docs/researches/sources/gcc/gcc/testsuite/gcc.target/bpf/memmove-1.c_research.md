# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/memmove-1.c

## Purpose
This target-specific regression test exists to ensure memmove is expanded inline rather than emitting a libcall. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_memmove`.
- Defined functions/entry points: `mov_1_nooverlap, mov_1_overlap, mov_1_arbitrary`.
- Declared tagged types: `struct context`.
- Harness mode: `compile` with options `"-O2"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-times=1).

## Control Flow
The compiler mainly needs to lower `mov_1_nooverlap, mov_1_overlap, mov_1_arbitrary`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_memmove.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2"`. Pass/fail is partly determined by dg-final assembler scans.
