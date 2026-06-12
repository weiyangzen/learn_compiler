# Research: sources/gcc/gcc/dwarf2codeview.cc

## Purpose

This file translates GCC's already-built DWARF DIE graph into Microsoft CodeView debug records. It emits `.debug$S` symbol/line/file subsections and `.debug$T` type records so PE/COFF toolchains can consume GCC debug info in CodeView form instead of DWARF. The implementation is only compiled when `CODEVIEW_DEBUGGING_INFO` is enabled.

## Important APIs and Data Structures

- Exported hooks used by the DWARF producer:
  - `codeview_source_line`
  - `codeview_begin_block`
  - `codeview_end_block`
  - `codeview_start_source_file`
  - `codeview_switch_text_section`
  - `codeview_end_epilogue`
  - `codeview_abstract_function`
  - `codeview_debug_early_finish`
  - `codeview_debug_finish`
- File/symbol/line state:
  - `codeview_source_file` stores source filename, string-table offset, file number, and MD5 checksum.
  - `codeview_function` tracks one concrete or inlined function body, its line blocks, parent inline context, and end label.
  - `codeview_line_block` groups lines by source file inside a function.
  - `codeview_symbol` represents pending global/static data symbols and procedure symbols before final emission.
- Type state:
  - `codeview_type` caches DIE-to-CodeView type-number mappings and whether the cached entry is only a forward reference.
  - `codeview_custom_type` models emitted LF_* leaf records such as `LF_POINTER`, `LF_FIELDLIST`, `LF_STRUCTURE`, `LF_PROCEDURE`, `LF_FUNC_ID`, and `LF_MFUNCTION`.
  - `codeview_subtype` models field-list members like `LF_MEMBER`, `LF_ENUMERATE`, `LF_BCLASS`, and `LF_INDEX`.
  - `codeview_deferred_type` tracks types that must be revisited after early traversal because only a forward reference was available initially.
- Hash tables are central to deduplication and lookup:
  - `strings_htab`, `types_htab`, `func_htab`, `string_id_htab`, `inlinee_lines_htab`, `cv_func_htab`.

## Control Flow

The file runs in two phases.

First, GCC calls incremental hooks while generating code and DWARF. `codeview_start_source_file` canonicalizes the path and computes the file MD5. `codeview_source_line` creates internal labels and appends line entries to the current `codeview_function`. `codeview_begin_block` and `codeview_end_block` detect inline scopes and create nested `codeview_function` nodes for inline-site tracking. `codeview_switch_text_section` and `codeview_end_epilogue` terminate the current function range when code moves to a cold section or reaches the epilogue.

Second, once the translation unit DIE tree is available, `codeview_debug_early_finish` walks the compile unit's immediate children and turns `DW_TAG_variable` and `DW_TAG_subprogram` DIEs into pending CodeView symbol records via `add_variable` and `add_function`. That step also flushes deferred type work.

Type translation is driven by `get_type_num`. It dispatches on DWARF tags to helpers for base, pointer/reference, const/volatile, enum, struct/class/union, array, subroutine, typedef, and pointer-to-member forms. Many helpers allocate `codeview_custom_type` nodes, append them to the custom type list, and return monotonically assigned type numbers starting at `FIRST_TYPE`. Struct and enum handling may emit chains of `LF_FIELDLIST` records with `LF_INDEX` overflow links when record size would exceed `MAX_FIELDLIST_SIZE`.

Final output happens in `codeview_debug_finish`. It switches to `.debug$S`, writes the C13 signature, then emits the string table, file checksums, line tables, optional inlinee-line data, and queued symbol records. It then flushes deferred types again, writes `.debug$T` custom types if any exist, and frees all transient lists and hash tables.

## Dependencies

- GCC DWARF and tree infrastructure:
  - `dwarf2out.h` for `dw_die_ref`, attribute accessors, DIE navigation, and declaration lookup.
  - `tree.h`, `function.h`, `rtl.h`, `langhooks.h`, `target.h`, `output.h` for current function state, assembler emission, and target/language properties.
- File hashing and diagnostics:
  - `md5.h` for source-file checksums.
  - `errors.h` for `internal_error`.
- Backend assembly output services:
  - `targetm.asm_out.internal_label`
  - `targetm.asm_out.named_section`
  - `integer_asm_op`, `output_addr_const`, `ASM_OUTPUT_ASCII`, `ASM_OUTPUT_ALIGN`
- The file also relies on CodeView constants and record layouts documented externally in binutils `gas/codeview.h` and Microsoft's PDB headers, but those are not pulled in as code dependencies here.

## Integration Points

- The header advertises this file as a "Debug Format Interface" used from `dwarf2out.cc`.
- It consumes GCC-generated DWARF DIEs rather than generating debug metadata from frontend trees directly.
- It shares function/declaration identity with GCC through `lookup_decl_die`, `cfun`, lexical blocks, and DWARF location attributes.
- Output is integrated at the assembler stream level, so correctness depends on GCC's section switching and label emission conventions matching PE/COFF/CodeView expectations.

## Risks

- Many translations are partial by design. Unsupported or malformed DWARF patterns usually collapse to type `0` or skip emission, which can silently reduce debug fidelity.
- `write_function` has an explicit `FIXME`: `debug_start` and `debug_end` currently cover the whole function instead of true prologue/epilogue boundaries.
- Array handling assumes unsigned `DW_AT_upper_bound` subranges, which the comments note is valid for C/C++ but not other languages.
- Forward-reference repair is fragile enough to require a second `flush_deferred_types` during finalization, especially for nested structs referenced before their full definitions.
- Register/location translation and optimized variable range handling are architecture- and var-tracking-sensitive; mismatches here can produce unusable local variable views in debuggers.
- Source-file hashing opens the original source file at emission time. Missing or unreadable source files trigger `internal_error`, so debug generation is not tolerant of absent inputs.

## Test and Build Signals

- The entire implementation is guarded by `#ifdef CODEVIEW_DEBUGGING_INFO`, so builds without that configuration exclude it entirely.
- The file emits concrete CodeView subsection signatures like `CV_SIGNATURE_C13`, `DEBUG_S_SYMBOLS`, `DEBUG_S_LINES`, `DEBUG_S_STRINGTABLE`, `DEBUG_S_FILECHKSMS`, and `DEBUG_S_INLINEELINES`, which are strong format-level signals of intended linker/debugger compatibility.
- There are multiple `gcc_assert` and `internal_error` paths, indicating the file expects GCC's own DWARF producer to satisfy specific invariants.
- The comments repeatedly rely on linker deduplication of duplicate type records, so successful end-to-end behavior depends on downstream PE/COFF linkers honoring CodeView merging rules.
- No standalone tests are embedded here; verification signals in this source are limited to assertions, emitted record structure, and compile-time feature gating.
