# Research: sources/gcc/include/dwarf2.def

## Purpose
This file is the authoritative catalog of DWARF numeric constants used by GCC-side consumers. It is not a normal header with declarations; instead it is a macro-fed data file that enumerates tags, forms, attributes, operations, encodings, call frame opcodes, name index attributes, and unit types across DWARF 2 through newer revisions plus GNU and vendor extensions.

## Important APIs/data structures
The core interface is the inclusion protocol. An includer defines macro families such as `DW_FIRST_TAG`, `DW_TAG`, `DW_TAG_DUP`, `DW_END_TAG`, and analogous forms for `FORM`, `AT`, `OP`, `ATE`, `CFA`, `IDX`, and `UT`, then includes `dwarf2.def`. The file supplies the complete constant stream: standard entries like `DW_TAG_compile_unit`, `DW_FORM_addr`, `DW_AT_name`, `DW_OP_regx`, `DW_CFA_def_cfa`, `DW_IDX_compile_unit`, and `DW_UT_compile`, plus GNU and vendor extensions such as `DW_TAG_GNU_annotation`, `DW_AT_GNU_dwo_name`, `DW_OP_GNU_variable_value`, and AArch64-specific CFA/OP codes.

## Control flow
There is no runtime control flow. The "flow" is preprocessor-driven: each section begins with a `DW_FIRST_*` invocation, emits a sequence of macro callbacks, and terminates with `DW_END_*`. Duplicate-value aliases are deliberately separated into `..._DUP` callbacks so includers can choose a preferred spelling or retain alternate names.

## Dependencies
The file depends entirely on the includer defining the expected macro set. It carries no include directives of its own. Its semantic dependency is the DWARF specification family and accumulated GNU/vendor extensions documented in comments.

## Integration points
`dwarf2.h` is the primary integration point in this subset, using the file to synthesize enums. Other code can reuse the same list to build lookup tables, switch-generated printers, validation maps, or documentation outputs while keeping one source of truth for numeric assignments.

## Risks
Because this file is contract data, any numeric mistake propagates into all generated enums and lookup helpers. Alias handling is especially sensitive: a consumer that ignores `..._DUP` entries may silently drop accepted spellings. The file also mixes standard, GNU, HP, MIPS, Apple, PGI, VMS, GNAT, UPC, and AArch64 values, so downstream code must be careful not to treat every enumerator as universally portable.

## Test/build signals
The structure strongly signals generator-style reuse: sectioned macros, duplicate callbacks, and comments about standards evolution. Build success depends on includers defining the full macro protocol. Regression signals should include compile checks that the generated enums or tables still build, plus spot checks that standard and extension values stay aligned with expected DWARF encodings.
