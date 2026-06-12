# Research: sources/gcc/gcc/config/rs6000/xcoff.h

## Purpose
This header configures the `rs6000` backend for XCOFF object generation, primarily targeting AIX-style assembler and linker behavior. It establishes object format identity, sectioning rules, label policies, unwind encoding, and a large set of target hook overrides.

## Important APIs/Data Structures
- Object-format identity comes from `TARGET_OBJECT_FORMAT OBJECT_XCOFF`, `XCOFF_DEBUGGING_INFO`, and `OBJECT_FORMAT_COFF`.
- `MY_ISCOFF(magic)` recognizes several AIX and import/export-file magic numbers.
- `ASM_OUTPUT_SPECIAL_POOL_ENTRY_P` decides when constants or references can use special TOC-oriented pool handling.
- Target hooks are redirected to many `rs6000_xcoff_*` helpers, including section selection, relocation masks, naming, file start/end, and common-symbol emission.
- Emission macros define label syntax, globalization, internal labels, skip/common directives, `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, and DWARF/EH data-relocation helpers.

## Control Flow
Like most target headers, control flow is declarative and macro-driven. The most important branch is `ASM_OUTPUT_SPECIAL_POOL_ENTRY_P`, which decides whether a constant-pool entry is special based on TOC availability, RTL shape, mode size, and floating-point policy. `ASM_OUTPUT_EXTERNAL` contains the only nontrivial procedural macro body: it scans external names for dollar signs, rewrites them to underscores for the assembler, and emits a `.rename` directive to preserve the original symbol identity.

## Dependencies
- The file depends heavily on rs6000 XCOFF helper functions such as `rs6000_xcoff_select_section`, `rs6000_xcoff_file_start`, `rs6000_xcoff_declare_function_name`, and `rs6000_output_symbol_ref`.
- It uses AIX/XCOFF assembler and loader expectations, including `.csect`, `.llong`, `.space`, `.comm`, `.lcomm`, `.rename`, and DWARF relocation helpers.
- Optional TLS behavior is gated by `HAVE_AS_TLS`.

## Integration Points
- This is the core bridge between GCC's generic assembly hooks and AIX/XCOFF-specific emission rules.
- It integrates exception handling with XCOFF by choosing data-relative versus PC-relative encodings depending on whether referenced symbols are global.
- It also enforces assembler naming constraints, especially the prohibition on dollar signs in identifiers.

## Risks
- Alias handling is intentionally asymmetric: `ASM_OUTPUT_DEF` is a no-op because normal `.set` semantics do not match middle-end expectations on AIX. That means alias support relies on declaration-time emission elsewhere, which is easy to break.
- Name rewriting for dollar signs is subtle and could cause symbol mismatches if any caller assumes raw names can pass through unchanged.
- The comment `FASCIST_ASSEMBLER` reflects real assembler limitations, so GNU-assembler-style assumptions are unsafe here.

## Test/Build Signals
- Good signals include successful emission of `.csect`-based objects, correct handling of common symbols, and working exception/unwind metadata in both 32-bit and 64-bit modes.
- Failures are likely to appear as assembler rejections, unresolved aliases, or loader issues rather than C-level compile errors.
