# Research: sources/gcc/gcc/config/riscv/gen-riscv-mtune-texi.cc

## Purpose
Generates the Texinfo list of valid `-mtune=` strings from the RISC-V core definition table.

## Important APIs/data structures
- `main()`.
- `std::vector<std::string> tuneNames`.
- `RISCV_TUNE(TUNE_NAME, PIPELINE_MODEL, TUNE_INFO)` expansion over `riscv-cores.def`.

## Control flow
The program writes a static Texinfo preamble, collects all tune names from `riscv-cores.def`, prints each as a Texinfo sample entry, and then appends the note that all valid `-mcpu=` values are also valid tune strings.

## Dependencies
Depends on the tune rows in `riscv-cores.def`.

## Integration points
Documentation generator used when building the manual so the published `-mtune` list follows the backend definition source.

## Risks
Minimal logic means low implementation risk, but the generated format is rigid and duplicates are not filtered. Documentation quality fully depends on the source table.

## Test/build signals
No embedded tests. Errors show up as malformed manual output or stale option documentation if the generator is skipped.
