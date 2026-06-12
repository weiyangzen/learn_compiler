# Research: sources/gcc/gcc/config/riscv/riscv-ext-mips.def

## Purpose
This file contributes MIPS-branded vendor extensions to the RISC-V extension registry. It currently defines conditional-move and prefetch style extensions under the `xmips` group.

## Important APIs/Data Structures
- `DEFINE_RISCV_EXT(...)` entries for:
  - `xmipscmov`
  - `xmipscbop`
- Both entries use:
  - supported version `1.0`
  - empty dependency lists
  - `FLAG_GROUP` = `xmips`
  - unallocated feature-bit metadata

## Control Flow
There is no runtime control flow. The file’s entries are declarative and expanded by the extension registry generator.

## Dependencies
The file depends on the macro schema from `riscv-ext.def` and is included by that master registry file.

## Integration Points
- Enables architecture strings and generated flags to reference the MIPS vendor extensions consistently.
- Extends the same registry consumed by frontend parsing and feature reporting.

## Risks
The file is short, but the extension names become part of the accepted target grammar. Any typo changes command-line compatibility. Like the other vendor files, the unallocated feature-bit fields mean there is no completed mapping into the RISC-V C API bitset.

## Test/Build Signals
The file requests `make riscv-regen` after modification. Failures would appear through stale generated extension artifacts or rejection of the extension names during target parsing.
