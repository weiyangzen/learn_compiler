# Research: sources/gcc/gcc/config/gcn/gen-gcn-device-macros.awk

## Purpose
This AWK generator reads `gcn-devices.def` and produces a header of spec-string macros used to translate `-march`, XNACK, SRAM ECC, wave64, CU mode, and code-object-version defaults into command-line fragments for the GCN toolchain.

## Important APIs/Data Structures
- AWK globals `list` and `generic_list`: accumulate per-device option macro names for later umbrella macros.
- Input contract: lines beginning with `GCN_DEVICE(` establish `gfx` and `NAME` fields for subsequent feature-default records.
- Generated macros per device:
  - `XNACK_<NAME>`
  - `SRAM_<NAME>`
  - `WAVE64_<NAME>`
  - `CU_<NAME>`
  - `GENERIC_<NAME>` when a generic code object version is declared.
- END-stage aggregate macros:
  - `ABI_VERSION_OPT`
  - `XNACKOPT`
  - `SRAMOPT`
  - `WAVE64OPT`
  - `CUMODEOPT`

## Control Flow
- `BEGIN` sets the field separator for macro-like input and emits the generated-file banner.
- On each `GCN_DEVICE(` line, the script captures the architecture spelling and macro suffix, appends `OPT_<NAME>` to `list`, and resets output grouping.
- Feature-specific regex rules emit one macro body per recognized HSACO default. Unsupported or unhandled patterns print an error to stderr and exit nonzero.
- The `Generic code obj version` rule extracts a numeric version and, when positive, emits a `GENERIC_<NAME>` macro while recording it in `generic_list`.
- `END` synthesizes umbrella `%{...}` GCC spec fragments, mapping the device-specific macros into final spec macros and defaulting ABI version 4 for non-generic cases.

## Dependencies
- Requires `gcn-devices.def` to present records in the expected textual order so feature-default comments follow the current `GCN_DEVICE`.
- Uses GNU AWK features such as `gensub` and `match(..., ..., array)`.
- The emitted comments explicitly track ABI-version behavior in relation to LLVM and `amdhsa.version` in `gcn.cc`.

## Integration Points
- Produces `$objdir/gcn-device-macros.h`, which downstream GCC specs consume when constructing offload compiler/linker command lines.
- Must stay synchronized with HSACO attribute enums and defaults used by `gcn.cc` and `mkoffload.cc`.
- The generated `ABI_VERSION_OPT` affects code-object-version selection for the AMDGPU offload flow.

## Risks
- The parser is text-shape sensitive; comment wording changes in `gcn-devices.def` can silently break generation or route to the explicit “unhandled HSACO default” failure path.
- `generic_list` only enables code object version 6 handling when the extracted version is positive; schema changes around generic metadata would alter emitted specs.
- The script assumes only the enumerated HSACO attribute forms exist. New enum variants require generator updates before device-table edits.

## Test/Build Signals
- Generation failures are immediate and explicit because unknown defaults cause stderr diagnostics and exit 1.
- Successful builds using generated specs are the practical signal that `gcn-devices.def` text still matches the generator.
- The banner and deterministic output indicate this is intended for checked-in or build-produced generated headers rather than hand maintenance.
