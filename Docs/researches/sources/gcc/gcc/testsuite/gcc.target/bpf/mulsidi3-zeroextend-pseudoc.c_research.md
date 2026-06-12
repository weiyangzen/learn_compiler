# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/mulsidi3-zeroextend-pseudoc.c

## Purpose
This target-specific regression test exists to make sure that we are emitting `wN *= wM' and not `rN *= wM' for a mul32 in pseudo-C assembly syntax when emitting assembly for a recognized *mulsidi3_zeroextend pattern. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `foo`.
- Harness mode: `compile` with options `"-O2 -masm=pseudoc"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=1, scan-assembler-not=1).

## Control Flow
The compiler mainly needs to lower `foo`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2 -masm=pseudoc"`. Pass/fail is partly determined by dg-final assembler scans.
