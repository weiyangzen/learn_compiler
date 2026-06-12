# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/core-options-3.c

## Purpose
This target-specific regression test exists to this combination of options tries to enable CO-RE without BTF, and should produce an error. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Harness mode: `compile` with options `"-gbtf -gtoggle -mco-re"`.

## Control Flow
Control flow is intentionally minimal. The file exists primarily as compiler input, with the real pass/fail signal coming from whether the backend accepts it and whether the surrounding DejaGnu directives match the generated result.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-gbtf -gtoggle -mco-re"`.
