# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/core-options-1.c

## Purpose
This target-specific regression test exists to -gbtf for the BPF target should enable CO-RE support automatically. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_preserve_access_index`.
- Defined functions/entry points: `foo`.
- Declared tagged types: `struct A`.
- Harness mode: `compile` with options `"-gbtf"`.

## Control Flow
The file builds around `foo`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_preserve_access_index.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-gbtf"`.
