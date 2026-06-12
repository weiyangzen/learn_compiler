# Research: sources/gcc/gcc/config/m68k/m68k-devices.def

## Purpose
Declares the canonical list of supported M68K and ColdFire devices, including family, multilib representative, microarchitecture, ISA, and feature flags. It is a shared data source for both C code and build scripts.

## Important APIs/Data Structures
- Repeated `M68K_DEVICE (NAME, ENUM_VALUE, FAMILY, MULTILIB, MICROARCH, ISA, FLAGS)` entries.
- Encoded fields:
  - user-facing `-mcpu` string
  - `enum target_device` value
  - family representative
  - multilib representative
  - microarchitecture class
  - ISA class
  - `FL_*` feature flags
- The table covers:
  - classic 680x0 CPUs
  - ColdFire V1/V2/V3/V4/V4e families
  - special variants like `fidoa`

## Control Flow
This file contains no control flow itself. Consumers define `M68K_DEVICE` and re-include the file to generate enums, option tables, or lookup structures.

## Dependencies
- Depends on consumers providing a suitable `M68K_DEVICE` macro.
- Flag names and architecture identifiers must match definitions in surrounding M68K backend headers and code.
- Parsed by `genopt.sh` and included by `m68k-opts.h`.

## Integration Points
- Drives `enum target_device` generation in `m68k-opts.h`.
- Feeds `-mcpu=` option-table generation in `genopt.sh`.
- Likely underpins backend device-to-feature mapping in `m68k.cc` through repeated inclusion.

## Risks
- This is authoritative configuration data, so inconsistencies between family, multilib, ISA, and flags can distort code generation or multilib selection.
- Consumers assume one-line macro entries and stable field ordering; formatting changes can break scripts.
- Representative-device choices encode policy that affects multilib grouping.

## Test/Build Signals
- Signals include successful generation of enums/options, valid `-mcpu=` parsing for all listed names, and multilib selection tests that confirm representative mappings behave as intended.
