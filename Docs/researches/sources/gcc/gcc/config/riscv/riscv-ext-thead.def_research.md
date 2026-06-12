# Research: sources/gcc/gcc/config/riscv/riscv-ext-thead.def

## Purpose
This file declares the T-Head vendor extension family for the shared RISC-V extension registry. It is a comparatively large vendor definition set covering address generation, bitmanip, cache management, indexed memory operations, vector support, and more.

## Important APIs/Data Structures
- `DEFINE_RISCV_EXT(...)` entries for extensions including:
  - `xtheadba`, `xtheadbb`, `xtheadbs`
  - `xtheadcmo`, `xtheadcondmov`
  - `xtheadfmemidx`, `xtheadfmv`
  - `xtheadint`, `xtheadmac`
  - `xtheadmemidx`, `xtheadmempair`
  - `xtheadsync`, `xtheadvector`
- All use version `1.0`, empty dependency lists, `FLAG_GROUP` = `xthead`, and unallocated feature-bit metadata.

## Control Flow
The file is purely declarative. The including generator expands these entries into extension metadata, flags, and documentation.

## Dependencies
It depends on the `DEFINE_RISCV_EXT` contract from `riscv-ext.def`. Several other listed files rely on these names indirectly, especially the core database and the C frontend pragma handling for `xtheadvector`.

## Integration Points
- Supplies vendor extension names referenced by multiple T-Head core definitions in `riscv-cores.def`.
- Provides the extension name used by `riscv-c.cc` for the `xtheadvector` pragma and intrinsic macro exposure.
- Feeds generated extension flags and parsing support for T-Head ISA strings.

## Risks
This file’s size increases the chance of naming drift and stale generated artifacts. Because `xtheadvector` is used in both target parsing and frontend macro/pragma handling, inconsistencies would have cross-layer effects. All feature-bit positions remain unallocated, limiting external feature-bit completeness.

## Test/Build Signals
The file requires `make riscv-regen` after edits. Breakage would appear in generated extension tables, T-Head core parsing, or frontend vector intrinsic enablement tied to `xtheadvector`.
