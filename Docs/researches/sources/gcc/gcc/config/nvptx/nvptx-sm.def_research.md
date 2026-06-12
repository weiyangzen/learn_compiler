# Research: sources/gcc/gcc/config/nvptx/nvptx-sm.def

## Purpose
This `.def` file is the single authoritative list of supported NVPTX SM architecture levels. Other scripts and headers expand it to derive enums, feature macros, option metadata, and device-property lists.

## Important APIs/data structures
- Macro-driven entries `NVPTX_SM (30, ...)` through `NVPTX_SM (89, ...)`.
- Optional separator macro `NVPTX_SM_SEP`, defaulted if not provided, then undefined at the end.

## Control flow
There is no executable flow. Consumers define `NVPTX_SM` and optionally `NVPTX_SM_SEP`, include this file, and receive a repeated expansion over the architecture list.

## Dependencies
- Consumed by `nvptx-opts.h`, `gen-h.sh`, `gen-opt.sh`, `gen-multilib-matches.sh`, `gen-omp-device-properties.sh`, and C/C++ sources that iterate the architecture list.

## Integration points
- Serves as the synchronization point for all NVPTX architecture-derived artifacts.
- Prevents duplication of the supported SM list across scripts and source files.

## Risks
- Order matters because several consumers assume ascending SM values.
- Editing the list without regenerating dependent files leads to immediate inconsistency across the backend.

## Test/build signals
- Regeneration diff of derived files is the main signal.
- Backend and script self-consistency across all consumers is more important here than any standalone test.
