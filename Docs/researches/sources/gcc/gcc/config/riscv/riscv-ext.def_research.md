# Research: sources/gcc/gcc/config/riscv/riscv-ext.def

## Purpose
This is the master declarative database for RISC-V ISA extensions in the GCC RISC-V port. It documents the schema for extension definitions, enumerates the standard and profile-related extensions, assigns feature-bit positions where available, and includes vendor extension subfiles at the end.

## Important APIs/Data Structures
- The central macro contract is `DEFINE_RISCV_EXT(...)`.
- The documented fields are:
  - `NAME`
  - `UPPERCASE_NAME`
  - `FULL_NAME`
  - `DESC`
  - `URL`
  - `DEP_EXTS`
  - `SUPPORTED_VERSIONS`
  - `FLAG_GROUP`
  - `BITMASK_GROUP_ID`
  - `BITMASK_BIT_POSITION`
  - `EXTRA_EXTENSION_FLAGS`
- The file assigns real feature-bit slots for many standard extensions and uses `EXT_FLAG_MACRO` for umbrella extensions such as `a`.
- It ends by including `riscv-ext-corev.def`, `riscv-ext-sifive.def`, `riscv-ext-thead.def`, `riscv-ext-ventana.def`, `riscv-ext-mips.def`, `riscv-ext-andes.def`, and `riscv-ext-spacemit.def`.

## Control Flow
There is no runtime control flow, but there is a strong include-time dataflow:
1. The includer defines `DEFINE_RISCV_EXT`.
2. This file emits hundreds of extension definitions across base, integer, floating-point, vector, crypto, privilege, and profile-related groups.
3. Vendor extension files are appended into the same stream.
4. The includer turns that stream into generated code, tables, flags, or documentation.

## Dependencies
The file depends on the includer to supply `DEFINE_RISCV_EXT` and on constants like `ISA_SPEC_CLASS_20191213`, `BITMASK_NOT_YET_ALLOCATED`, and `EXT_FLAG_MACRO`. It also depends on the vendor subfiles maintaining the same schema.

## Integration Points
- Source of truth for extension names and versions.
- Feeds architecture parsing, target feature flags, generated documentation, and feature-bit reporting.
- Supplies the extension namespace consumed by core definitions, profiles, and builtin macro emission.

## Risks
This file is highly central. Any typo can affect parsing, target flags, predefined macros, and externally visible feature-bit reporting. Its bit-position fields must stay synchronized with the external RISC-V C API specification. The many `BITMASK_NOT_YET_ALLOCATED` entries make partial support explicit but also create room for accidental assumptions by downstream code.

## Test/Build Signals
The header comment explicitly requires `make riscv-regen` after changes, making generated artifacts part of the maintenance contract. Breakage would show up broadly: failed builds from generated enum drift, incorrect target parsing, stale documentation, or wrong feature-bit reporting.
