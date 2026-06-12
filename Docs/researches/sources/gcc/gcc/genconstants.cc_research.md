# Research: sources/gcc/gcc/genconstants.cc

## Purpose
`genconstants.cc` generates `insn-constants.h` from machine-description constant and enum declarations, emitting `#define`s for standalone constants and C `enum` definitions plus metadata for MD-defined enums.

## Important APIs/Data Structures
- `print_md_constant`: callback over `md_constant` entries; emits only constants not attached to a parent enum.
- `print_enum_type`: callback over `enum_type`; emits the enum body, `NUM_<ENUM>_VALUES`, and an extern declaration for `<enum>_strings[]`.
- MD reader entry point: `noop_reader reader`.
- MD-side structures: `md_constant`, `enum_type`, `enum_value`.

## Control Flow
`main` initializes a `noop_reader` and reads the MD files. That initialization populates internal tables for constants and enums. The program then prints the generated header guard, traverses constants with `reader.traverse_md_constants`, traverses enums with `reader.traverse_enum_types`, and closes the header. `print_enum_type` also synthesizes an uppercase `NUM_<enum>_VALUES` macro using `ACONCAT` plus `upcase_string`, and declares the corresponding string array that `genenums.cc` will later define.

## Dependencies
- `bconfig.h`, `system.h`, `coretypes.h`, `errors.h`, `statistics.h`, `vec.h`, `read-md.h`.
- Shared MD reader traversal APIs and MD data structures.
- String helpers/macros such as `ACONCAT` and `upcase_string`.

## Integration Points
- Produces `insn-constants.h`, which other generated and handwritten GCC code includes for numeric constants and enum declarations.
- Explicitly pairs with `genenums.cc`, which defines the `<enum>_strings[]` arrays declared here.
- Avoids `gensupport.cc` intentionally to keep dependencies minimal because it only needs `(define_constants ...)` and enum metadata, not instruction patterns.

## Risks
- Standalone constants are filtered by `!def->parent_enum`; if the MD reader's enum/constant relationship changes, output shape changes.
- `NUM_<ENUM>_VALUES` uses `def->num_values`, which assumes the MD reader already assigned a dense count consistent with downstream expectations.
- There is no duplicate-name handling in this file; it assumes the MD reader has already validated the input tables.

## Test/Build Signals
- Reader initialization failure returns `FATAL_EXIT_CODE`.
- Successful output is a compilable `GCC_INSN_CONSTANTS_H` header whose enum declarations match the `*_strings[]` definitions generated separately.
- stdout flush/close failures are explicitly checked.
