# Research: sources/gcc/gcc/config/riscv/riscv-ext-sifive.def

## Purpose
This file declares SiFive-specific vendor extensions for the shared RISC-V extension registry. The definitions cover power-state, vector coprocessor, clip, and matrix-multiply style features.

## Important APIs/Data Structures
- `DEFINE_RISCV_EXT(...)` entries for:
  - `xsfcease`
  - `xsfvcp`
  - `xsfvfnrclipxfqf`
  - `xsfvqmaccdod`
  - `xsfvqmaccqoq`
- Most entries are dependency-free; `xsfvcp` depends on `zve32x`.
- All entries use `FLAG_GROUP` = `xsf` and version `1.0`.

## Control Flow
There is no local control flow. Each declaration is consumed by the generated extension infrastructure when `riscv-ext.def` includes this file.

## Dependencies
The file depends on the extension-generation macro and on the meaning of the shared field conventions documented by `riscv-ext.def`. The `xsfvcp` dependency on `zve32x` is the notable semantic dependency expressed here.

## Integration Points
- Extends accepted ISA strings with SiFive vendor names.
- Contributes metadata used for flag generation and documentation generation.
- Provides a vendor extension name that is also recognized by `#pragma riscv intrinsic` in `riscv-c.cc` through `"xsfvcp"`.

## Risks
The explicit link between `xsfvcp` and pragma handling means naming drift would break both architecture parsing and pragma-based intrinsic enablement. Unallocated feature-bit fields again mean incomplete external bitset exposure.

## Test/Build Signals
The file requires `make riscv-regen` after changes. Regressions would be visible as stale generated code, broken parsing of SiFive vendor extension names, or mismatches between pragma strings and extension metadata.
