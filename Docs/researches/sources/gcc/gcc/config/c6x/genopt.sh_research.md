# Research: sources/gcc/gcc/config/c6x/genopt.sh

## Purpose
This script generates `c6x-tables.opt`, the option-enum table for C6X ISA names. It turns the canonical ISA list in `c6x-isas.def` into GCC option metadata used by `-march=`.

## Important APIs/Data Structures
The external interface is `genopt.sh <config-dir>`, where the script reads `<config-dir>/c6x-isas.def` and writes the generated `.opt` file to stdout. Its core logic is the `awk` program that scans `C6X_ISA(...)` lines, strips quotes from the ISA name, and emits `EnumValue` blocks with monotonically increasing integer values.

## Control Flow
The script first prints a fixed banner and the `Enum`/`Name(c6x_isa)` declaration. It then runs `awk` over `c6x-isas.def`, incrementing `value` once per `C6X_ISA` entry and printing one GCC option-table stanza per ISA. The result is deterministic and entirely driven by source-file order.

## Dependencies
It depends on the exact `C6X_ISA(NAME,DEVICE,FLAGS)` shape of `c6x-isas.def`. The generated enum values are consumed by option parsing and then interpreted in `c6x.cc`, where `c6x_option_override` indexes `all_isas` using the parsed option result.

## Integration Points
`config/c6x/t-c6x` regenerates `c6x-tables.opt`, and `config.gcc` adds that generated file to `extra_options` for `tic6x` targets. The option enum that emerges here is the bridge between command-line parsing and the runtime ISA table in the backend.

## Risks
The biggest risk is silent coupling through ordering: the numeric values emitted here must stay aligned with the `all_isas` array built from the same definition file. If the generator logic or table construction diverges, `-march=` could resolve to the wrong ISA without obvious compile-time errors. Like the other generator scripts, it also lacks strict shell error handling.

## Test/Build Signals
`t-c6x` includes the rule that rebuilds `c6x-tables.opt`, and `config.gcc` wires the generated file into the target option set. Build failures tend to appear during option-table generation or later as incorrect `-march=` handling for `tic6x` targets.
