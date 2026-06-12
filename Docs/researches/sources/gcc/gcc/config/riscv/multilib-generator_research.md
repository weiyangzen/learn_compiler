# Research: sources/gcc/gcc/config/riscv/multilib-generator

## Purpose
Generates `MULTILIB_*` makefile fragments for the RISC-V port by expanding architecture, ABI, extension, and code-model combinations into required and reusable library variants.

## Important APIs/data structures
- `arch_canonicalize(...)` wrapper that shells out to the sibling `arch-canonicalize` script.
- Expansion helpers `_expand_combination`, `expand_combination`, and `unique`.
- Global accumulators `arches`, `abis`, `required`, and `reuse`.

## Control flow
The script parses CLI options for `--cmodel` and `-misa-spec`, then iterates over configuration strings of the form `<arch>-<abi>-<extra>-<extensions>`. For each configuration it canonicalizes the base arch, expands extension combinations like `a*b`, builds alternate reusable arches, filters unsupported large-model RV32 cases, and finally prints `MULTILIB_OPTIONS`, `MULTILIB_DIRNAMES`, `MULTILIB_REQUIRED`, and `MULTILIB_REUSE`.

## Dependencies
Depends on Python stdlib and on the sibling `arch-canonicalize` script, which it invokes as a subprocess for normalization. Output shape is tailored to GCC multilib makefile consumption.

## Integration points
This is a build-system generator used during RISC-V target configuration. It translates a compact multilib specification into the exhaustive makefile metadata GCC needs to build and reuse libraries.

## Risks
The script trusts canonicalization output and uses several global accumulators across loops, so ordering and duplication behavior matter. It also shells out for every canonicalization, making behavior dependent on the sibling script and adding latency.

## Test/build signals
The file explicitly notes a missing TODO test. Regressions surface as wrong library directory trees, missing required multilibs, or incorrect reuse mappings during target library builds.
