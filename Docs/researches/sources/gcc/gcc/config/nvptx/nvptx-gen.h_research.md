# Research: sources/gcc/gcc/config/nvptx/nvptx-gen.h

## Purpose
This generated header exposes one convenience macro per supported NVPTX SM level, allowing backend code to test whether the selected ISA is at least a given architecture.

## Important APIs/data structures
- `TARGET_SM30` through `TARGET_SM89`, each defined as a comparison on `ptx_isa_option` against the matching `PTX_ISA_SMxx` enum.
- Generated-file banner and embedded copyright block.

## Control flow
No executable control flow. The header contributes boolean-like macro predicates used by other compilation units during compilation.

## Dependencies
- Generated from `gen-h.sh` and sourced from `nvptx-sm.def`.
- Depends on `ptx_isa_option` and enum constants declared elsewhere, notably `nvptx-opts.h`.

## Integration points
- Included by NVPTX source files such as `nvptx-c.cc`.
- Provides a stable macro layer so users of the SM list do not need to re-parse the `.def` file directly.

## Risks
- As a generated file, it can become stale if `nvptx-sm.def` changes without regeneration.
- Backend code may assume the set is complete and ordered; missing entries break feature tests.

## Test/build signals
- The read-only generated banner is a clear regeneration signal.
- Validation is usually a regeneration diff and successful compilation of files using `TARGET_SMxx`.

