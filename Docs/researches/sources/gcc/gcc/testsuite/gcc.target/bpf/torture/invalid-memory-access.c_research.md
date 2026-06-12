# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/torture/invalid-memory-access.c

## Purpose
This target-specific regression test exists to { dg-do run { xfail *-*-* } }. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `SEC`.
- Declared tagged types: `struct trace_event_raw_sys_enter`.
- Included dependencies: `"vmlinux.h", <bpf/bpf_helpers.h>, <bpf/bpf_tracing.h>`.
- Harness mode: `run { xfail *-*-* }` with options `-Wall`.

## Control Flow
The file builds around `SEC`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. Local/source dependencies visible in the file are "vmlinux.h", <bpf/bpf_helpers.h>, <bpf/bpf_tracing.h>. Most semantic weight is carried by locally declared scalar/vector aliases and struct/enum types rather than by external libraries.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation.

## Test/Build Signals
DejaGnu requests `run { xfail *-*-* }`. Key options are `-Wall`.
