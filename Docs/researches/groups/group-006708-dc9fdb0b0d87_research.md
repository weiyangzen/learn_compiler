## `sources/llvm-project/llvm/test/DebugInfo/X86/asm-macro-line-number.s`
Purpose: regression test for `llvm-mc -g` line table emission through nested `.macro` expansion with preprocessor `#line` remapping. Important symbols are `return`, `return2`, `function`, and `function2`; the `CHECK` lines assert both `movl` and `retl` inherit caller source line `reduced.S:8/43`, not macro-definition lines from `macros.h`. Dependencies are MC asm parsing plus FileCheck text matching. Risk/study note: this is brittle to `.loc` formatting, but it isolates a real integration point between macro expansion and debug location tracking.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dbg-asm.s`
Purpose: verifies debug section relocations generated from plain assembly debug info for COFF and ELF i386 targets. The only code body (`_a`) is incidental; the real checks are relocation entries from `.debug_info` to `.debug_abbrev`/`.debug_line` and from `.debug_aranges` to `.debug_info`, with target-specific relocation kinds (`IMAGE_REL_I386_SECREL` vs `R_386_32`). Dependencies are `llvm-mc`, object format lowering, and `llvm-readobj -r`. Risk: relocation spellings and section naming are format-sensitive, so this catches backend/linker-facing regressions early.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-cu-index-overlap.s`
Purpose: negative verifier test for overlapping contributions in `.debug_cu_index`/`.debug_tu_index`. It hand-builds v5 package index tables with 2 section columns (`DW_SECT_INFO`, `DW_SECT_ABBREV`) and overlapping offset/size rows; expected behavior is that CU overlap in abbrev is diagnosed and TU overlap in info is diagnosed, while shared non-info TU sections are intentionally tolerated. Dependencies are package index parsing in `llvm-dwarfdump --verify`. Study note: comments explain the DWARF limitation around 32-bit index offsets and shared TU non-info sections; risk is high brittleness because hashes/sections are deliberately malformed.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-cu-index-unknown-section.s`
Purpose: ensures `llvm-dwarfdump -debug-cu-index` can print unknown section column IDs instead of failing. The hand-built v2 `.debug_cu_index` uses section ID `9` plus normal `DW_SECT_INFO`; expected dump labels the former as `Unknown: 9` and still prints ranges. Dependency is dwarfdump’s index table pretty-printer. Risk/study note: useful for forward-compatibility and malformed/extended inputs; output wording is the fragile part.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-frame-cie-id-dwarf64.s`
Purpose: regression for DWARF64 `.debug_frame` parsing where an FDE with CIE pointer `0xffffffff` must not be misclassified as a CIE just because that value resembles a DWARF32 CIE ID. Important layout is DWARF64 mark, length, FDE CIE pointer, initial location, and range; expected result is failure to resolve a CIE. Dependency is `llvm-dwarfdump -debug-frame` row decoding. Risk: frame parsing bugs here can silently corrupt unwind/debug interpretation.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-frame-dwarf64.s`
Purpose: positive coverage for DWARF64 `.debug_frame` parsing of both a CIE and an FDE. Symbols `.LCIE`/`.LFDE` encode the 64-bit unit marker, 64-bit length fields, CIE ID `0xffffffffffffffff`, standard CFA parameters, and an FDE that references the CIE by section-relative pointer. Dependencies are MC section layout and dwarfdump frame decoding. Study note: this is the canonical “good” counterpart to the previous negative test.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macinfo-strp.s`
Purpose: validates that legacy `.debug_macinfo` rejects macro opcodes that belong to newer `*_strp` encoding families. The section contains only byte `5` (`DW_MACRO_define_strp`), and expected output is `DW_MACINFO_invalid`. Dependency is `llvm-dwarfdump -debug-macro`, which dumps both macro formats. Risk: small but important format-boundary test so new opcode tables do not bleed into old section semantics.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macinfo-strx.s`
Purpose: same boundary test as above, but for `*_strx`-style opcode `11` inside `.debug_macinfo`. Expected result is again `DW_MACINFO_invalid`. Dependency and risk are the same: it protects the parser from conflating DWARFv5 macro encodings with legacy macinfo records.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-dwarf64.s`
Purpose: confirms `llvm-dwarfdump` can parse DWARF64 `.debug_macro` units, including imports and `strp` string references. `LMacro0` is a v5 DWARF64 unit with flags `offset_size_flag|debug_line_offset_flag`, a `DW_MACRO_import` to `LMacro1`, and `LMacro1` carries `DW_MACRO_define_strp`/`undef_strp` entries into `.debug_str`. Dependencies are macro-unit header parsing, DWARF64 offset-size handling, and string resolution. Risk: offset width bugs here would misread imports or strings across the whole macro subsystem.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-empty-macro-offset.s`
Purpose: negative test for `DW_MACRO_*_strx` when the owning CU has no discoverable macro contribution. Minimal `.debug_info`/`.debug_abbrev` define a v5 CU without `DW_AT_macros`, while `.debug_macro` starts with opcode `11`; expected error is `Macro contribution of the unit not found`. Dependency is the linkage from unit attributes to macro-section contributions. Study note: this checks contextual validation, not just local opcode decoding.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-empty-str-offset.s`
Purpose: negative test for `DW_FORM_strx` lookup in macro data when the CU points to a macro unit but lacks a valid string-offsets table. `.debug_info` includes `DW_AT_macros`, `.debug_macro` contains `DW_MACRO_define_strx`, and expected failure is `DW_FORM_strx used without a valid string offsets table`. Dependencies are CU attribute interpretation plus macro/string-offset integration. Risk: without this check, parsers may read garbage offsets.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-gnu.s`
Purpose: exercises GNU extension `.debug_macro` format (version 4) rather than DWARFv5 standard opcodes. Important opcodes are `DW_MACRO_GNU_start_file`, `define_indirect`, `undef_indirect`, and `transparent_include`, with strings in `.debug_str` and nested imported unit `.Lmacro1`. Dependency is dwarfdump’s legacy GNU macro decoder. Study note: it demonstrates that the tool must keep separate opcode vocabularies for GNU and standard formats.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-macinfo.s`
Purpose: verifies that one object may contain both `.debug_macro` and `.debug_macinfo`, and dwarfdump emits both correctly. The first section uses v5 `DW_MACRO_start_file`/`define_strp`; the second uses legacy `DW_MACINFO_start_file`/`define`. Dependencies are dual-section dispatch in `llvm-dwarfdump -debug-macro` and `.debug_str` lookup. Risk: easy place for one parser to shadow or suppress the other.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-multi-cu-strx.s`
Purpose: tests multi-CU `.debug_macro` content where each CU has its own `DW_AT_str_offsets_base` and `DW_AT_macros`, and macro bodies use `DW_MACRO_*_strx`. Important data: two back-to-back CU headers, two macro unit contributions, two contributions in `.debug_str_offsets`, and shared `.debug_str`. Dependency is correct per-unit string table selection. Risk/study note: this catches a common bug class where the parser reuses the previous CU’s string-offset base.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-strp-dwo.s`
Purpose: positive DWO-path test for `.debug_macro.dwo` using `DW_MACRO_*_strp`. Strings are stored in `.debug_str.dwo`, and macro operands are section-relative offsets (`label - .debug_str.dwo`). Dependency is split-DWARF section naming and `.dwo` string resolution. Risk: `.dwo` sections often have slightly different relocation/basing rules from normal sections.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-strx-dwo.s`
Purpose: positive DWO-path test for `.debug_macro.dwo` using `DW_MACRO_*_strx`. It adds `.debug_str_offsets.dwo`, `.debug_info.dwo`, and `.debug_abbrev.dwo` so the macro parser can discover the owning split CU and its macro contribution. Dependencies are split-CU header parsing, `DW_AT_macros`, and DWO string-offset lookup. Study note: this is the fuller split-DWARF analogue of the non-DWO `strx` tests.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-v5.s`
Purpose: baseline DWARFv5 `.debug_macro` test in DWARF32 format with nested files, `define_strp`, `undef_strp`, and imported secondary macro unit. Important symbols are `.Lcu_macro_begin0` and `.Lmacro1`; strings live in `.debug_str`. Dependency is standard v5 macro decoding and import-offset handling. Risk: output is formatter-sensitive, but it provides core functional coverage.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug_frame-invalid-cie-offset.s`
Purpose: negative `.debug_frame` test where an FDE contains an invalid 32-bit CIE pointer `0x12345678`. Expected dump prints `cie=<invalid offset>` and emits follow-on row-decoding/CIE-resolution errors. Dependency is frame record lookup and bounds checking in dwarfdump. Study note: this protects against crashes and misleading successful decodes on corrupt frame data.

## `sources/llvm-project/llvm/test/DebugInfo/X86/debugline-endsequence.s`
Purpose: checks MC’s open line-table handling when multiple text sections rely on section-end labels to emit `end_sequence`. Two sections (`.text.f1`, `.text.f2`) each use `.loc`; expected output has two `end_sequence` rows at the same address boundary semantics. Dependency is `llvm-mc` line table generation and dwarfdump printing. Risk: section-splitting bugs can lose or duplicate end markers.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarf-empty-expression.s`
Purpose: verifies DWARFv5 loclists can encode an empty location expression. The `.debug_loclists` table contains one `DW_LLE_offset_pair` whose expression size byte is `0`, followed by end-of-list; expected dump prints `<empty>`. Dependency is loclists parsing with zero-length exprloc acceptance. Study note: empty expressions are edge cases that frequently trigger parser assumptions.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-bogus-LNE.s`
Purpose: robustness test for malformed and unknown extended line opcodes in `.debug_line`. It synthesizes two DWARF v4 line tables: one with zero-length and unrecognized extended ops, another with an incorrect `DW_LNE_end_sequence` length; checks both verbose dump text and warning emission. Dependencies are line-table state machine, LEB decoding, and error reporting. Risk: this is explicitly crash-prevention territory for syntactically odd but parseable inputs.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-aranges.s`
Purpose: exercises `.debug_aranges` dumping across empty tables, 4-byte and 8-byte address sizes, and DWARF64 format. Each case hand-builds header fields (`version`, `cu_offset`, `addr_size`, padding) and termination tuples, with expected printed ranges. Dependency is aranges header parsing and tuple iteration. Study note: this is a compact matrix test for format/width handling.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loc-error-cases.s`
Purpose: table-driven negative test for legacy `.debug_loc` parsing under several truncation modes plus one unknown-register case. `--defsym CASEn=0` selects progressively longer malformed fragments; a minimal `.debug_info` CU supplies address size. Dependencies are old location-list parser and expression decoder. Risk/study note: the single-file matrix keeps many EOF/size bugs covered without separate fixtures.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loc-error-cases2.s`
Purpose: end-to-end `.debug_info` + `.debug_loc` test for good, out-of-bounds, and truncated `DW_AT_location` offsets on formal parameters `x0`, `x1`, and `x2`. `x0` points to a valid two-entry loclist, `x1` to `0xdeadbeef`, and `x2` to a list whose declared expr size overruns section end. Dependencies are DIE attribute decoding, sec-offset resolution, and location dump/error printing. Risk: validates that failures stay localized to the broken attribute instead of poisoning the whole CU dump.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-dwarf64.s`
Purpose: positive DWARF64 loclists test. The `.debug_loclists` header uses the 64-bit marker, 64-bit total length, two offset table entries, and two `DW_LLE_offset_pair` lists with constant-stack-value expressions. Dependencies are DWARF64 loclists header parsing and offset-table addressing. Study note: this complements the 32-bit/error loclists tests with a clean 64-bit reference layout.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-error-cases.s`
Purpose: negative matrix for DWARFv5 `.debug_loclists` truncation/malformed data. CASE1-6 progressively omit operands or truncate the location expression/ULEB sizes; CASE7 uses unsupported LLE kind `0x47`. Dependency is new loclists parser, especially LEB and expression-size validation. Risk: malformed loclists are easy crash vectors because table headers and per-entry payload sizes are mixed encodings.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-error-cases2.s`
Purpose: end-to-end counterpart to the legacy loc test, but for DWARFv5 loclists. A valid parameter `x0`, an out-of-range offset `x1`, and a truncated loclist `x2` are referenced from a v5 CU; expected output mixes correct rendering and targeted errors. Dependencies are v5 unit headers, `DW_FORM_sec_offset` location attributes, and loclists table decoding. Study note: useful for comparing legacy `.debug_loc` and v5 `.debug_loclists` behavior.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-names.s`
Purpose: comprehensive `.debug_names` dumper test for multiple contributions, two DWARF32 indexes, and one DWARF64 index. It hand-builds bucket arrays, hashes, string offsets, abbreviation tables, and entry payloads referencing fake `.debug_info` offsets; checks printed headers, bucket contents, abbreviations, and entry forms such as `DW_IDX_die_offset`, `DW_IDX_type_unit`, and `DW_IDX_type_hash`. Dependencies are name-index parser across both width formats. Risk: highly layout-sensitive, but it exercises many fields that real producers rarely vary in one file.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-pubnames.s`
Purpose: verifies `.debug_pubnames` dumping in DWARF64 format. The hand-built header carries DWARF64 mark, 64-bit unit offset/size, then two name tuples (`foo`, `bar`). Dependency is pubnames parser and 64-bit field handling. Study note: small fixture, but it covers an older section format still encountered in toolchains.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-header-64.s`
Purpose: tests that dwarfdump handles a DWARF32 v5 CU pointing at a DWARF64 v5 line-table header, on both ELF and Mach-O via `--defsym`. Important config is dual section naming, one abbrev describing `DW_AT_stmt_list`, and a line header with v5 directory/file format tables using `DW_FORM_strp`. Dependencies are cross-format unit/line parsing plus object-format-specific section naming. Risk/study note: mixed-width debug metadata is uncommon and a good source of hidden assumptions.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-header.s`
Purpose: broad header-coverage fixture for v4/v5 compile units, partial units, split CUs, v4/v5 type units, and v4/v5 line tables including `.dwo` variants. It uses shared abbrev tables, `.debug_str`/`.debug_str.dwo`, `.debug_line_str`, `.debug_str_offsets.dwo`, and empty line programs to check header decoding rather than program execution. Dependencies span most core DWARF unit header parsers and the verifier. Study note: this file is effectively a compact reference of unit-header shapes and line header schema changes across DWARF generations.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-infinite-loop.s`
Purpose: regression test against infinite recursion while resolving pretty-printed type names in `.debug_info`. The hand-assembled DIE graph models a C++ alias/member-pointer scenario around forward-declared `t1`, typedef-like `t2`, and a formal parameter type chain; lookup starts at offset `0x62`. Dependency is type name rendering in `llvm-dwarfdump --debug-info=<offset>`. Risk: name-resolution recursion bugs can hang tooling even when raw parsing is correct.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-dwo.s`
Purpose: ensures `.debug_line.dwo` can be dumped either completely or starting from a specific contribution offset. Two back-to-back v4 line tables are encoded; the first full dump should show both, while `-debug-line=0x32` should show only the second. Dependencies are `.dwo` line-section selection and offset-based table lookup. Study note: this validates partial-section introspection, not just global dumps.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-mismatch.s`
Purpose: warns when CU address size and actual line-table address size disagree. On `i686-linux-gnu`, `.debug_info` claims 8-byte addresses, but MC-generated `.debug_line` uses 4-byte addresses; expected output is a mismatch warning. Dependency is cross-check logic between unit metadata and line-table header/program encoding. Risk: without this, consumers may silently decode addresses incorrectly.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-only.s`
Purpose: verifies dwarfdump can dump a standalone DWARFv5 line table with no associated CU. The line header uses `.debug_str` for directories and `.debug_line_str` for file names, and the minimal program contains `DW_LNE_set_address` plus `DW_LNE_end_sequence`. Dependencies are line-table parsing without unit context and address-size pickup from the header itself. Study note: useful for tools operating on stripped or partial debug data.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-baseaddr-exe.s`
Purpose: checks range-list base-address handling on a linked executable input, not just a relocatable object. The test itself is only a harness around a prebuilt ELF binary and asserts resolved `DW_AT_low_pc` plus three concrete ranges. Dependency is `llvm-dwarfdump -v` against a real executable image. Risk: executable relocation/application behavior differs from object-file-relative cases.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-baseaddr.s`
Purpose: tests legacy `.debug_ranges` with base-address selection entries and also two failure modes. The first CU has valid ranges spanning `.text` and `.text.foo1`, the second points `DW_AT_ranges` past the section, and the third points at an invalid list body. Dependencies are range-list decoding, section-relative symbol resolution, and diagnostic paths. Study note: comments/checks make clear how base-address entries switch section context.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-unrelocated.s`
Purpose: verifies dwarfdump can still present useful `.debug_ranges` from unrelocated object data, including section names and unique-section indices in verbose mode. The CU’s `DW_AT_low_pc` is zero and the range tuples are raw symbol references from `.text.foo1` and distinct `.text.foo2` sections. Dependencies are relocatable object reading and verbose/raw/diff output modes. Risk: tests presentation logic when absolute addresses are not yet known.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rela-dwo.s`
Purpose: warns when true DWARF `.dwo` sections unexpectedly carry relocations, while ignoring non-debug sections whose names merely end in `.dwo`. The main split CU uses `.debug_abbrev.dwo`, `.debug_info.dwo`, `.debug_str_offsets.dwo`, and `.debug_str.dwo`; explicit `.reloc` directives inject relocations to trigger warnings. Dependencies are split-DWARF consumers and relocation scanning. Study note: this is a policy/diagnostic test, not a decoding test.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rnglists-dwarf64.s`
Purpose: DWARF64 analogue of the v5 rnglists test, covering full CUs with `DW_AT_rnglists_base`, `DW_FORM_sec_offset` and `DW_FORM_rnglistx`, plus split-DWO rnglists and invalid offsets. Important sections are `.debug_rnglists` and `.debug_rnglists.dwo` with offset tables and `DW_RLE_start_end`, `start_length`, `base_address`, and `offset_pair` encodings. Dependencies are 64-bit unit headers, range-list table parsing, package/split behavior, and error reporting. Risk: many offset-width interactions make this a high-value regression test.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rnglists-zero-length.s`
Purpose: crash-proofing for degenerate `.debug_rnglists` input whose total length is too small even for a complete header. The section is just `.long 0`, and expected behavior is a precise error message rather than assertion failure. Dependency is table-length validation before deeper parsing. Study note: this guards a historically assertion-prone boundary.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rnglists.s`
Purpose: baseline DWARF32 v5 rnglists test with full CUs, split CU, valid `DW_FORM_sec_offset` and `DW_FORM_rnglistx`, and invalid base/offset cases. The `.debug_rnglists` and `.debug_rnglists.dwo` tables model both direct range lists and offset-table-indexed lookup. Dependencies are v5 unit parsing, range-list decoding, and split/package semantics. Risk/study note: this is the central 32-bit coverage file for rnglists behavior.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-dwp.s`
Purpose: validates DWP handling of `.debug_str_offsets.dwo` contributions shared across multiple CUs/TUs, including one pre-v5/GNU-style contribution. Important pieces are three string-offset contributions, mixed unit versions in `.debug_info.dwo`/`.debug_types.dwo`, and `.debug_cu_index`/`.debug_tu_index` section-column metadata pointing each unit at the right contribution. Dependencies are package index interpretation and per-unit string-offset base selection. Risk: wrong contribution routing will silently print strings from another object’s namespace.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-invalid-5.s`
Purpose: ensures a degenerate `.debug_str_offsets` section with only one byte is treated as a gap rather than crashing or fabricating a contribution. There is no accompanying unit; the check is just section dump output `Gap, length = 1`. Dependency is standalone string-offset section dumper logic. Study note: this is minimal but valuable for section-walking robustness.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-invalid-6.s`
Purpose: negative test for overlapping DWARFv5 string-offset contributions. Two v5 CUs reference overlapping bases in `.debug_str_offsets`; expected result is an overlap error. Dependencies are CU header parsing, `DW_AT_str_offsets_base` collection, and overlap detection across contributions. Risk: overlap bugs can cause one CU to borrow another’s string table without obvious symptoms.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-invalid.s`
Purpose: broad invalid-input matrix for `.debug_str_offsets` covering truncated 32-bit and 64-bit headers, invalid length, length past section end, overlapping contributions, wrong-width contribution referenced from a 64-bit unit, and offsets beyond section size. Nine CUs with different header widths and bases are used to drive specific diagnostics. Dependencies are per-unit contribution validation and section-wide overlap checking. Study note: this is the main negative suite for str-offsets invariants.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-macho.s`
Purpose: Mach-O-specific v5 string-offsets test, paralleling the ELF coverage but using `__DWARF,__debug_*` section names and mixed `DW_FORM_strx`, `strx1/2/3/4`. It has one DWARF32 CU, one DWARF64 CU, and one type unit sharing a handcrafted `__debug_str_offs` section with a gap and mixed-width contributions. Dependencies are Mach-O section mapping and string-index resolution across multiple form widths. Risk: object-format differences here are easy to overlook if only ELF tests exist.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-dwarf64-dwo.s`
Purpose: checks pre-v5 DWARF64 split units using `DW_FORM_strx` against a `.debug_str_offsets.dwo` section that has no v5 header, only raw 64-bit entries. It includes one DWARF64 CU and one DWARF64 type unit plus `.debug_str.dwo` and `.debug_abbrev.dwo`. Dependencies are legacy DWO string-index semantics and DWARF64 unit parsing. Study note: this covers the GCC/GNU transitional format, not standard v5 tables.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-dwarf64-dwp.s`
Purpose: DWP/package variant of the previous scenario, with one DWARF32 CU and one DWARF64 CU sharing a `.debug_str_offsets.dwo` section whose contributions therefore use different entry widths. `.debug_cu_index` supplies the per-unit offsets and sizes. Dependencies are package index routing plus mixed-width contribution dumping. Risk: if entry size is inferred globally instead of per-contribution, one of the two CUs will decode incorrectly.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-invalid.s`
Purpose: negative test for pre-standard DWO/DWP `.debug_str_offsets.dwo` truncation. The section is a single byte, and in DWP mode the CU index explicitly points at that one-byte contribution; expected error is `length exceeds section size`. Dependencies are legacy str-offsets handling and, conditionally, package index consumption. Study note: this ensures old-format compatibility code still validates bounds.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets.s`
Purpose: main positive DWARFv5 string-offsets coverage for normal and split units. It combines two CUs, one TU, one split CU, one split TU, mixed contribution widths (DWARF32 and DWARF64), a deliberate gap, and many string-index form widths (`strx`, `strx1..4`) plus type references. Dependencies are section dumpers, unit attribute decoding, `.dwo` handling, and verifier behavior. Study note: this is the canonical reference fixture for how LLVM expects v5 string-offset contributions to look.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-dwarf64.s`
Purpose: verifies package-file reading of a DWARF64 `.debug_info.dwo` CU via `.debug_cu_index`. Important pieces are the DWARF64 CU header in `.debug_info.dwo`, a simple abbrev in `.debug_abbrev.dwo`, and a v2-style package index pointing at both contributions. Dependency is DWP unit discovery plus DWARF64 unit-header parsing. Risk: package code often assumes DWARF32 contributions unless explicitly tested.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-cu-index.s`
Purpose: positive parser/dumper test for pre-standard GCC/DebugFission `.debug_cu_index` version 2. The file hand-builds a single-row matrix over seven section kinds (`INFO`, `ABBREV`, `LINE`, `LOC`, `STR_OFFSETS`, `MACINFO`, `MACRO`) and checks the printed column names and ranges. Dependency is dwarfdump’s old package-index schema support. Study note: this is schema coverage more than semantic unit decoding.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-loc.s`
Purpose: ensures pre-v5 package CUs read location data from `.debug_loc.dwo`, with the base offset from `.debug_cu_index` applied. The split CU contains a variable `a` with `DW_AT_location` sec-offset zero; the index’s `DW_SECT_LOC` entry points into `.debug_loc.dwo` after 0x13 bytes of padding, so correct adjustment is observable. Dependencies are v2 package index interpretation and legacy DWO location-list decoding. Risk: off-by-base errors here produce valid-looking but wrong loclists.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-tu-index.s`
Purpose: positive parser/dumper test for pre-standard version 2 `.debug_tu_index`. The single entry spans `TYPES`, `ABBREV`, `LINE`, and `STR_OFFSETS` columns. Dependency is TU-package index schema support distinct from CU indexes. Study note: it is structurally simple but keeps the old TU path alive.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-cu-index.s`
Purpose: positive parser/dumper test for standard DWARFv5 `.debug_cu_index`. It covers v5 header layout (`.short` version + padding) and modern column names including `LOCLISTS`, `MACRO`, and `RNGLISTS`. Dependency is the standards-compliant package-index parser. Risk: easy place to regress column-name mapping or version-specific header interpretation.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-loclists.s`
Purpose: ensures v5 package CUs pull location lists from `.debug_loclists.dwo`, including both `DW_FORM_sec_offset` and `DW_FORM_loclistx` attributes. The real loclists table is deliberately preceded by a dummy table so the index’s base offset must be honored; entries `LLL0` and `LLL1` use `DW_LLE_startx_length`. Dependencies are v5 DWP index routing and loclists table-offset arithmetic. Study note: this is the v5 replacement for the older `dwp-v2-loc.s`.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-rnglists.s`
Purpose: checks DWP handling of split-CU `DW_FORM_rnglistx` against `.debug_rnglists.dwo`, especially that the index-provided section offset rebases the chosen table correctly. Two rnglist tables exist, and the CU index points at the second one; within that table, index `1` should resolve to `LRLT1List1`. Dependencies are v5 package index routing and rnglists offset-table interpretation. Risk: without correct rebasing, lookup would target the dummy first table.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-tu-index.s`
Purpose: positive parser/dumper test for standard DWARFv5 `.debug_tu_index`. The single-row matrix covers `INFO`, `ABBREV`, `LINE`, and `STR_OFFSETS`; the check also suppresses any spurious “could not find unit with signature” noise. Dependency is TU index support under the standard v5 schema. Study note: small but important distinction from pre-v5 TU index format.

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-tu.s`
Purpose: verifies that DWARFv5 split type units can be found in package files using `.debug_tu_index`, and that the abbreviation base from the index is added correctly. `.debug_abbrev.dwo` is padded so the real abbrev table begins 16 bytes into the section; `.debug_info.dwo` contains a split type unit with a child structure type `foo`. Dependencies are TU index routing plus split type-unit header parsing. Risk: abbreviation-base mishandling would typically surface as nonsense DIE tags.

## `sources/llvm-project/llvm/test/DebugInfo/X86/eh-frame-cie-id.s`
Purpose: regression for `.eh_frame` FDE parsing where CIE pointer `0xffffffff` must not be mistaken for a `.debug_frame`-style CIE ID. The file contains only one FDE-like record and expects `missing CIE`. Dependency is `llvm-dwarfdump -debug-frame` handling of `.eh_frame`’s distinct semantics. Study note: `.eh_frame` and `.debug_frame` are similar enough that accidental code sharing bugs are plausible.

## `sources/llvm-project/llvm/test/DebugInfo/X86/eh-frame-invalid-version-zero.s`
Purpose: confirms `.eh_frame` CIE version `0` is rejected. The record is minimal: length, CIE ID `0`, then version byte `0`; expected output is `unsupported CIE version`. Dependency is CIE header validation in the `.eh_frame` path. Risk: accepting nonsensical versions can desynchronize the rest of the parser.

## `sources/llvm-project/llvm/test/DebugInfo/X86/eh-frame-invalid-version.s`
Purpose: same validation as above, but for version `2`, documenting that LLVM only supports `.eh_frame` CIE version `1`. Dependency is identical CIE-version gating. Study note: paired with version-zero test to pin both lower and upper invalid bounds.

## `sources/llvm-project/llvm/test/DebugInfo/X86/eh-frame-truncated.s`
Purpose: truncation robustness test for `.eh_frame`. The section is only a 4-byte length field claiming more data, so dwarfdump must report `unexpected end of data at offset 0x4`. Dependency is early bounds checking before frame record decoding. Risk: classic malformed-input crash case.

## `sources/llvm-project/llvm/test/DebugInfo/X86/gnu-public-names-multiple-cus-2.s`
Purpose: verifies `.debug_gnu_pubnames` with multiple compile units prints distinct `unit_offset` values for each contribution. It uses two tiny `.debug_info` units and two corresponding `.debug_gnu_pubnames` headers with terminators only. Dependency is GNU pubnames section iteration over multiple contributions. Study note: the abbrev section is effectively a placeholder; the offsets are the real signal.

## `sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-abbrev-contribution-dwp.s`
Purpose: warning test for package CUs whose `.debug_cu_index` omits the abbreviation column entirely. The `.debug_info.dwo` CU and `.debug_abbrev.dwo` content are valid on their own, but the index `Section count` is deliberately `1` instead of `2`. Dependency is DWP consistency checking between index schema and unit needs. Risk: package tools must degrade with warnings rather than crash when indexes are incomplete.

## `sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-abbrev-offset-dwp.s`
Purpose: warns when a package CU contribution has non-zero abbreviation offset in its own unit header, which is invalid in this packaged context. The index supplies the abbrev contribution externally; the CU header still sets `Abbrev offset = 1`. Dependency is package-specific sanity checking on unit headers. Study note: distinguishes “raw unit correctness” from “package-correctness”.

## `sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-length-dwp.s`
Purpose: warning regression for inconsistent package index sizes. The CU itself is valid, but `.debug_cu_index` records its `.debug_info.dwo` contribution length as one byte too short, and dwarfdump should warn instead of crashing. Dependency is package index/unit-size cross-validation. Risk: size mismatches are common in corrupted DWP files and can otherwise cause truncated reads.

## `sources/llvm-project/llvm/test/DebugInfo/X86/invalid-unit-header.s`
Purpose: ensures units with incomplete mandatory split-unit headers are rejected rather than dumped. The `.debug_info.dwo` CU claims DWARFv5 split compile form but omits abbrev offset and DWO ID fields; the check asserts no `Compile Unit:` output appears. Dependency is strict unit-header parsing. Study note: this guards against lenient parsing that treats arbitrary payload bytes as later header fields.

## `sources/llvm-project/llvm/test/DebugInfo/X86/lit.local.cfg`
Purpose: local lit gate for this directory. It marks the directory unsupported unless `"X86"` is present in `config.root.targets`, so all these tests only run on builds with X86 enabled. Dependency is LLVM’s lit configuration API. Risk is low; this is purely test-suite scoping.

## `sources/llvm-project/llvm/test/DebugInfo/X86/skeleton-unit-verify.s`
Purpose: verifier test for `DW_TAG_skeleton_unit` invariants. The abbrev table defines one skeleton unit with `DW_CHILDREN_no` and another with `DW_CHILDREN_yes`; two v5 skeleton CUs then exercise both cases, and verification should warn that one abbrev says children exist while the DIE has none, and error that skeleton compilation units must not have children. Dependencies are `llvm-dwarfdump --verify` unit/DIE validation paths. Study note: this is semantic verification, not just syntax parsing.

## `sources/llvm-project/llvm/test/DebugInfo/X86/symbolize_function_start.s`
Purpose: integration test spanning assembly generation, split DWARF, `llvm-symbolizer`, and `llvm-dwarfdump -lookup`, specifically for function-start source attribution. The code emits line info that enters `test.h` after a function starts in `test.cpp`; skeleton and DWO debug info include GNU split-DWARF forms (`DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, `DW_FORM_GNU_str_index`, `DW_FORM_GNU_addr_index`) plus `.debug_addr`, pubnames/pubtypes, and line table scaffolding. Dependencies are broad: `llvm-mc`, split-DWARF file emission, symbolizer lookup, line table semantics, and GNU DWO form handling. Risk/study note: this is a high-value end-to-end fixture because a bug in any of skeleton CU, DWO CU, line table, or symbolizer policy can change the reported function start filename.
