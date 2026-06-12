# Research: sources/gcc/gcc/config/riscv/riscv-ext-corev.def

## Purpose
This file adds CORE-V vendor extensions to the shared RISC-V extension registry. It describes a small set of CORE-V ALU, branch, load, MAC, and SIMD capabilities in the same declarative format as the main extension database.

## Important APIs/Data Structures
- `DEFINE_RISCV_EXT(...)` entries for:
  - `xcvalu`
  - `xcvbi`
  - `xcvelw`
  - `xcvmac`
  - `xcvsimd`
- Each entry uses:
  - `FLAG_GROUP` = `xcv`
  - version `1.0`
  - empty dependency list
  - unallocated feature-bit metadata

## Control Flow
The file contains no executable logic. Its macro entries are consumed by the extension-generation machinery to create names, flags, and lookup data.

## Dependencies
It depends on the `DEFINE_RISCV_EXT` macro and the surrounding generation context provided by `riscv-ext.def`.

## Integration Points
- Makes CORE-V extension names available to architecture parsing and generated extension metadata.
- Feeds the same flag and documentation pipeline used by the standard and other vendor extension files.

## Risks
As with the other vendor extension files, this one relies entirely on correct metadata. Wrong names or groups would affect user-visible `-march` strings and feature checks. Feature-bit placeholders indicate incomplete integration with the external C API feature-bit mapping.

## Test/Build Signals
No standalone tests are present. The file’s header also requires `make riscv-regen` after edits. Regression signals are generated code mismatches, parse failures for vendor extension names, or stale documentation artifacts.
