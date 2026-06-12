# Research: sources/gcc/gcc/config/ft32/ft32-protos.h

## Purpose
This header is the public prototype surface for FT32 backend helpers implemented in `ft32.cc` and referenced from machine descriptions or target headers.

## Important APIs/data structures
- Prologue/epilogue expansion: `ft32_expand_prologue`, `ft32_expand_epilogue`.
- Frame elimination: `ft32_initial_elimination_offset`.
- Assembly printing: `ft32_print_operand`, `ft32_print_operand_address`.
- Immediate/materialization helper: `ft32_load_immediate`.
- Bitfield encoding helper: `ft32_as_bitfield`.
- No local structs or enums are defined here; the file is purely declarations.

## Control flow
The header itself has no runtime flow. Its declarations enable:
- machine-description patterns to call FT32 prologue/epilogue emitters,
- output macros in `ft32.h` to dispatch operand printing into `ft32.cc`,
- instruction expansion helpers to reuse FT32 immediate and bitfield encoders.

## Dependencies
- Requires GCC backend types such as `FILE`, `rtx`, and `int32_t` to be visible before inclusion.
- Couples directly to symbol names implemented in `sources/gcc/gcc/config/ft32/ft32.cc`.

## Integration points
- Consumed by FT32 target headers and machine description files that need backend helper declarations without including the implementation.
- Serves as the narrow interface boundary between declarative target macros and imperative backend code.

## Risks
- Any signature drift between this file and `ft32.cc` would break compilation immediately.
- The header has no include guard in the excerpt, so it relies on inclusion discipline elsewhere.

## Test/build signals
- The main signal is a clean FT32 backend build. Prototype mismatches would surface as compile errors or warnings.
- Operand formatting or prologue/epilogue regressions would be caught indirectly by FT32 code-generation tests, not by this header alone.
