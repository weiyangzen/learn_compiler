# Research: sources/gcc/gcc/config/nvptx/gen-omp-device-properties.sh

## Purpose
This script emits a simple capability description for the NVPTX OpenMP/OpenACC device family, including supported architectures and all known SM ISA names.

## Important APIs/data structures
- Reads SM values from `nvptx-sm.def`.
- Emits fixed keys: `kind: gpu`, `arch: nvptx nvptx64`.
- Builds a space-separated `isa:` line containing `sm_<value>` entries.

## Control flow
The script gathers the SM list, prints fixed metadata lines, accumulates the ISA tokens in a shell variable, and prints the final ISA line.

## Dependencies
- POSIX shell, `dirname`, `grep`, `sed`.
- Depends on `nvptx-sm.def`.

## Integration points
- Feeds higher-level tooling that queries offload device properties for NVPTX.
- Shares the same architecture source list used by option/header generators.

## Risks
- Output is line-oriented and schema-light, so downstream parsers depend on exact spelling.
- Stale generated properties would misrepresent supported architectures to tooling.

## Test/build signals
- Validation is straightforward: regenerate and confirm the output contains the expected `kind`, `arch`, and complete `isa` list.
- The script’s simplicity makes drift from `nvptx-sm.def` the main failure mode.

