# Research: sources/gcc/gcc/config/darwin-sections.def

## Purpose
Defines the catalog of Darwin/Mach-O sections used by the GCC Darwin port. It is a data-driven section manifest that feeds enum creation, section object initialization, and section-selection logic elsewhere in the port.

## Important APIs/Data Structures
- Every line is a `DEF_SECTION(NAME, FLAGS, DIRECTIVE, OBJC)` entry.
- The file covers code, data, coalesced sections, zero-sized-object escape sections, Objective-C ABI 0/1/2 metadata sections, symbol stub sections, exception sections, and ASan-specific sections.
- Key policy encoded here:
  - zero-sized object sections like `zobj_const_section`, `zobj_data_section`, and `zobj_bss_section` disable section anchoring.
  - Objective-C runtime generations get distinct section families.
  - PIC stubs and non-lazy pointers live in explicit import/data sections.

## Control Flow
There is no local runtime control flow. The file is included multiple times with different `DEF_SECTION` macro definitions to generate:
- `enum darwin_section_enum` in `darwin.h`
- `darwin_sections[]` initialization in `darwin.cc`

## Dependencies
- Inclusion sites define the meaning of `DEF_SECTION`.
- Section flags such as `SECTION_CODE`, `SECTION_WRITE`, `SECTION_MERGE`, and `SECTION_NO_ANCHOR` come from GCC’s section framework.
- Some directives depend on macros like `MACHOPIC_NL_SYMBOL_PTR_SECTION` and `EH_FRAME_SECTION_NAME`.

## Integration Points
- `darwin.cc` uses the generated section IDs to route declarations, constants, ObjC metadata, EH data, and sanitizer artifacts.
- `darwin.h` exposes the resulting enum so macros and target hooks can reference the same section table consistently.

## Risks
- This file is policy-dense despite being declarative; a one-line change can alter object layout, coalescing, linker visibility, or anchor eligibility.
- Inclusion-order assumptions matter because the same data is reused for both enum and runtime section-object generation.

## Test/Build Signals
- No direct tests.
- Signals come from successful Darwin object emission and correct placement of text/data/ObjC/EH sections during assembly and linking.
