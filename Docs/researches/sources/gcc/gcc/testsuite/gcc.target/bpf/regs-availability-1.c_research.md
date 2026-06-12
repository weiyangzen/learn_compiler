# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/regs-availability-1.c

## Purpose
This target-specific regression test exists to the purpose of this test is to make sure that registers r7, r8 and r9 are available for register allocation. r9 used to be reserved as a stack pointer but not any longer. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `bar`.
- Harness mode: `compile` with options `""`.

## Control Flow
The file builds around `bar`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `""`.
