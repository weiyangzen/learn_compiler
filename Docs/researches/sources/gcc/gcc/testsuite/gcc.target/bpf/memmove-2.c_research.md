# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/memmove-2.c

## Purpose
This is a negative/diagnostic regression test that feeds the backend a deliberately constrained construct and relies on DejaGnu directives to confirm the expected error or warning surface.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_memmove`.
- Defined functions/entry points: `mov_2_unsupported`.
- Typedefs or packed scalar/vector aliases: `__u32`.
- Declared tagged types: `struct context`.
- Harness mode: `compile` with options `"-O2"`.
- Diagnostic expectations are encoded with `dg-error` directives.

## Control Flow
The file builds around `mov_2_unsupported`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_memmove.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. Diagnostic wording and source-location expectations can shift when frontend validation code is reorganized.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2"`. Expected diagnostics are part of the oracle.
