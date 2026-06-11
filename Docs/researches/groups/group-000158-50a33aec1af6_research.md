## `sources/binutils-gdb/binutils/dwarf.h`
- Purpose: central Binutils DWARF support header for parsed section headers, DIE-derived type models, debug-section registry, and cross-file globals/APIs used by DWARF readers/displays.
- Important symbols: `DWARF2_Internal_*` structs mirror `.debug_line`, `.debug_info`, `.debug_pubnames`, `.debug_aranges`; `generic_type` plus `base_type`/`type_def`/`enum_type`/`tab_type`/`member_parent`/`type_ptr`/`type_ref`/`variable_type` model selected DIEs; `debug_info` tracks CU-scoped bases and loc/range tables.
- Configuration/integration: `enum dwarf_section_display_enum` explicitly must stay in the same order as `debug_displays[]`; `struct dwarf_section` abstracts compressed/uncompressed/XCOFF names and relocation metadata; many `extern int do_debug_*` flags drive section-selection behavior elsewhere.
- Dependencies: includes `dwarf2.h` for `enum dwarf_unit_type`; assumes `bfd` types, `bool`, `error`, `_()`, `read_leb128`, allocator helpers, relocation callback `reloc_at`, and separate-debug-file plumbing are provided by clients/other translation units.
- Risks: header embeds a lot of global mutable state; type-linking uses DIE offsets plus `linked`/`displayed` booleans to avoid infinite recursion, so incorrect lifecycle handling can create loops or incomplete renders; LEB macros mutate `start` and rely on implicit variable types/casts.
- Study notes: `ptr_die_offset` fields are the deferred-link mechanism for DIE cross references; `variable_type` captures `DW_AT_location` only for `DW_OP_addr`; `report_leb_status` interprets bit 0 as EOF and bit 1 as overflow.

## `sources/binutils-gdb/binutils/elfcomm.c`
- Purpose: shared low-level helpers for ELF-oriented Binutils tools, especially byte-order conversion and archive/thin-archive member handling.
- Important symbols: diagnostic wrappers `error`/`warn`/`inform`; function pointers `byte_get`/`byte_put` with endian-specific implementations; archive helpers `setup_archive`, `setup_nested_archive`, `get_archive_member_name[_at]`, `make_qualified_name`.
- Dependencies: `sysdep.h`, `libiberty.h`, `bfd.h`, `filenames.h`, `aout/ar.h`, `elfcomm.h`; relies on `program_name`, translation macro `_()`, `lbasename`, `startswith`, `xmalloc`/`xstrdup`, stdio, and archive header layout.
- Integration role: used by tools such as `readelf`, `elfedit`, and archive-aware ELF utilities to normalize integer encoding and to traverse regular, thin, and nested archives consistently.
- Risks: many paths trust on-disk decimal header fields after `strtoul`; there are targeted overflow/corruption checks, but callers must still free partially initialized archive state on failure; nested thin-archive handling is stateful via `nested_member_origin` and single-entry cache.
- Study notes: `process_archive_index_and_symbols` supports both 32-bit and 64-bit archive indices; `byte_get_signed` only sign-extends up to 4-byte values and deliberately leaves 5-8 byte reads unchanged.

## `sources/binutils-gdb/binutils/elfcomm.h`
- Purpose: public interface for the shared ELF/archive helper layer implemented in `elfcomm.c`.
- Important symbols: prototypes for diagnostics and endian helpers, `BYTE_GET`/`BYTE_PUT` macros, `struct archive_info`, and archive traversal/name-construction APIs.
- Dependencies: `aout/ar.h` for `struct ar_hdr`; requires `FILE`, integer typedefs, `off_t`, and `ATTRIBUTE_PRINTF_1` from broader Binutils headers.
- Integration role: gives tools a common archive state object containing symbol table, long-name table, thin-archive metadata, and current header cursor.
- Risks: macros depend on array/object `sizeof(field)` semantics and will misbehave if passed pointers instead of fixed-size fields.
- Study notes: `streq` is local syntactic sugar only; `archive_info.next_arhdr_offset` is the running cursor used by callers while iterating archive members.

## `sources/binutils-gdb/binutils/elfedit.c`
- Purpose: command-line editor for selected ELF header fields, with optional GNU property note rewriting for x86/x86-64 binaries.
- Important symbols/config: global input/output filters for machine/type/OSABI/ABIVERSION; `elf_class`, `get_file_header`, `update_elf_header`, `process_archive`, `process_object`; under `HAVE_MMAP`, `update_gnu_property` and `elf_x86_feature`.
- Dependencies: BFD/ELF internal headers, `elfcomm.h` byte helpers, `bucomm.h`, `getopt_long`, filesystem/stat/mmap APIs, archive helpers from `elfcomm`.
- Integration role: edits both standalone ELF files and ELF objects stored in normal or thin archives; uses `byte_get`/`byte_put` selected from `EI_DATA` to rewrite headers in-place.
- Risks: only a small set of machine/type strings is supported; `update_elf_header` returns early if `output_elf_machine` already matches current `e_machine`, so pure type/OSABI/ABIVERSION changes depend on that guard not short-circuiting incorrectly; note parsing in `update_gnu_property` is bounds-checked but intricate and alignment-sensitive.
- Study notes: archive processing distinguishes external thin members vs nested archive proxies; x86 feature updates only touch `GNU_PROPERTY_X86_FEATURE_1_AND` notes in `PT_NOTE` segments of `ET_EXEC`/`ET_DYN` files.

## `sources/binutils-gdb/binutils/embedspu.sh`
- Purpose: shell pipeline that embeds an SPU ELF executable into a generated PowerPC relocatable object containing the image, relocation fixups, and a `spe_program_handle`.
- Important symbols/config: positional args `symbol_name input output`, GCC-style `FLAGS`, helper discovery via `find_prog`, validation via `readelf`, and generated symbols `__speelf__`, `__spetoe__`, `${SYMBOL}`, `${SYMBOL}_*`.
- Dependencies: `/bin/sh`, `dirname`, `sed`, `which`, `readelf`, `grep`, `sort`, `awk`, and a PowerPC-capable `gcc`/`xgcc`; relies on SPU section names like `.toe` and `._ea`, and SPU relocation names `R_SPU_PPU32/64`.
- Integration role: bridges SPU executables into PPC host builds by emitting inline assembler that `.incbin`s the SPU ELF and synthesizes PPC relocations/lookup tables for `_EAR_` and `_SPUEAR_` conventions.
- Risks: parsing is tightly coupled to `readelf` textual output formats and section naming; quoting is minimal, so unusual filenames/symbol names can break shell or assembler generation; failures often surface as generated `#error` directives rather than early shell validation.
- Study notes: `_EAR_` symbols in `.toe` become entries in `.data.spetoe`; `_EAR_` symbols elsewhere emit direct `.reloc`; section choice for embedded image changes based on `._ea` presence and PIC/PIE with relocations.

## `sources/binutils-gdb/binutils/emul_aix.c`
- Purpose: AIX-specific `ar` emulation layer controlling archive format defaults and 32/64-bit object acceptance.
- Important symbols/config: mutable policy flags `big_archive`, `X32`, `X64`; `check_aix` filters objects by BFD target vector; `ar_emul_aix_parse_arg` recognizes `-g`, `-X32`, `-X64`, `-X32_64`; exported `bin_aix_emulation`.
- Dependencies: `binemul.h`, `bfdlink.h`, COFF/XCOFF headers, `do_ar_emul_append`, `AR_EMUL_*` macros, and external BFD target vectors `rs6000_xcoff_vec`, `rs6000_xcoff64_vec`, `rs6000_xcoff64_aix_vec`.
- Integration role: plugs into the generic binutils emulation transfer table so archive operations can enforce AIX archive/member rules.
- Risks: `big_archive` is written but not read in this file, so behavior depends on external consumers; object filtering only checks known XCOFF vectors.
- Study notes: append path delegates to generic helper with `check_aix` callback, while replace path performs the list insertion directly after the same validation.

## `sources/binutils-gdb/binutils/emul_vanilla.c`
- Purpose: default/portable archive emulation binding with no platform-specific policy.
- Important symbols: single exported `bin_vanilla_emulation` struct.
- Dependencies: `binemul.h` and default emulation functions/macros declared there.
- Integration role: fallback `ar` emulation layer when no target-specific handling like AIX is needed.
- Risks: behavior is entirely delegated; this file is only a selector.
- Study notes: useful mainly as the baseline to compare against specialized emulations.

## `sources/binutils-gdb/binutils/filemode.c`
- Purpose: convert Unix-style mode bits into a 10-character `ls`-style permissions/type string.
- Important symbols: public `mode_string`; internal `ftypelet` and `setst`; many compatibility `#ifndef` definitions for permission and file-type macros.
- Dependencies: `sysdep.h`, `bfd.h`, `bucomm.h`, libc `stat` bit macros when available.
- Integration role: shared utility for user-facing output in Binutils programs that need human-readable file modes.
- Risks: portability fallbacks may not perfectly match host semantics on unusual systems; output buffer must have room for 10 chars and no terminator is added.
- Study notes: file type letters include less-common `'m'` multiplexer and `'n'` network cases when host macros exist; `setst` overlays setuid/setgid/sticky markers after base execute bits are emitted.

## `sources/binutils-gdb/binutils/is-ranlib.c`
- Purpose: build-time specialization wrapper that compiles `ar.c` in forced `ranlib` mode.
- Important symbols/config: macro `is_ranlib 1`, then textual inclusion of `ar.c`.
- Dependencies: whatever `ar.c` requires; this file itself is only a preprocessor shim.
- Integration role: produces a dedicated `ranlib` executable variant without duplicating source logic.
- Risks: behavior is tightly coupled to `ar.c` honoring the `is_ranlib` macro contract.
- Study notes: compare with `not-ranlib.c` and `maybe-ranlib.c` for the three mode-selection strategies.

## `sources/binutils-gdb/binutils/is-strip.c`
- Purpose: build-time specialization wrapper that compiles `objcopy.c` in forced `strip` mode.
- Important symbols/config: macro `is_strip 1`, then inclusion of `objcopy.c`.
- Dependencies: whatever `objcopy.c` requires.
- Integration role: creates a `strip` personality from shared `objcopy` implementation.
- Risks: same macro-coupling pattern as `is-ranlib.c`; debugging can be awkward because line ownership effectively lives in `objcopy.c`.
- Study notes: sibling files `not-strip.c` and `maybe-strip.c` show alternative fixed/runtime mode selection.

## `sources/binutils-gdb/binutils/maybe-ranlib.c`
- Purpose: runtime mode-selection flag object for code linked with `ar.o`.
- Important symbols/config: global `int is_ranlib = -1;`.
- Dependencies: expected by `ar.c`/link logic elsewhere.
- Integration role: indicates the final program should decide at runtime, likely from `argv[0]`, whether to behave as `ar` or `ranlib`.
- Risks: semantics are entirely external; wrong linkage combination would silently select the wrong personality.
- Study notes: complements the compile-time wrappers by providing a third “decide later” mode.

## `sources/binutils-gdb/binutils/maybe-strip.c`
- Purpose: runtime mode-selection flag object for code linked with `objcopy.o`.
- Important symbols/config: global `int is_strip = -1;`.
- Dependencies: expected by `objcopy.c`/link logic elsewhere.
- Integration role: enables one binary to switch between `objcopy` and `strip` behavior based on runtime naming or dispatch.
- Risks: same as `maybe-ranlib.c`; file is tiny but ABI-significant because the integer symbol value conveys mode.
- Study notes: useful to track when inspecting build-system target generation rather than user-visible logic.

## `sources/binutils-gdb/binutils/mclex.c`
- Purpose: lexer for Windows message compiler (`mc`) source files, producing parser tokens and maintaining keyword tables for message metadata.
- Important symbols/config: exported lexer state flags `mclex_want_nl`, `mclex_want_line`, `mclex_want_filename`; input setup via `mc_set_content`/`mc_set_inputfile`; tokenization via `yylex`; keyword registry rooted at `keyword_top`.
- Dependencies: `windmc.h`, `mcparse.h`, Unicode helpers (`unichar_*`, `unicode_from_codepage`), `wind_find_language_by_id`, `yylval`, `fatal`, `xexit`, `safe-ctype`, and libc I/O/string APIs.
- Integration role: front end for the Windows `.mc` parser, handling comments, identifiers, numeric literals with base prefixes, line/file-name special modes, and predefined groups like severity/facility/language.
- Risks: global mutable lexer state makes reentrancy impossible; `mc_set_inputfile` leaks duplicated basename strings; numeric parsing does not validate digits against chosen base, it just accumulates any hex-like character sequence.
- Study notes: keyword list is maintained sorted by length then lexical bytes for lookup/update; duplicate handling is group-sensitive, allowing some group updates while rejecting true duplicate keywords.

## `sources/binutils-gdb/binutils/nm.c`
- Purpose: full implementation of GNU `nm`, covering symbol reading, filtering, sorting, formatting, demangling, archive traversal, synthetic symbols, plugin/LTO awareness, and optional line-number lookup.
- Important symbols/config: output vtable `formats[]`; global option flags (`external_only`, `sort_by_size`, `dynamic`, `line_numbers`, `unicode_display`, etc.); symbol wrappers `extended_symbol_info` and `size_sym`; core flows `display_file`, `display_archive`, `display_rel_file`, `filter_symbols`, `sort_symbols_by_size`, `print_symbol`.
- Dependencies: large BFD stack (`bfd.h`, `elf-bfd.h`, COFF headers, ranlib/stab headers), demangler/plugin APIs, `bucomm.h`, `safe-ctype`, `getopt_long`, locale/i18n, and numerous BFD callbacks for minisymbols, sections, relocs, and line info.
- Integration role: canonical symbol-table inspection tool for both objects and archives; adapts output to BSD/SYSV/POSIX/just-symbols styles and supports ELF/COFF-specific size/type enrichments.
- Risks: many global flags make option interactions subtle; sorting-by-size depends on heuristics for formats lacking explicit size metadata; UTF-8 display logic transforms control bytes and uses static buffers; line-number support caches canonical symbols/relocs in `bfd_usrdata`, so lifecycle must match BFD close/free paths.
- Study notes: `SYM_SIZE` prefers ELF `st_size`, then COFF aux function size, then inferred size; undefined symbols are filtered specially in numeric sorts; plugin diagnostics are intentionally rate-limited via `report_plugin_err`.

## `sources/binutils-gdb/binutils/not-ranlib.c`
- Purpose: build-time specialization wrapper that compiles `ar.c` in forced non-`ranlib` mode.
- Important symbols/config: macro `is_ranlib 0`, then inclusion of `ar.c`.
- Dependencies: `ar.c`.
- Integration role: creates an `ar` personality that cannot switch to `ranlib`.
- Risks: entirely dependent on `ar.c` honoring the macro.
- Study notes: pairs with `is-ranlib.c`; the only difference is the macro value.

## `sources/binutils-gdb/binutils/not-strip.c`
- Purpose: build-time specialization wrapper that compiles `objcopy.c` in forced non-`strip` mode.
- Important symbols/config: macro `is_strip 0`, then inclusion of `objcopy.c`.
- Dependencies: `objcopy.c`.
- Integration role: produces a pure `objcopy` personality.
- Risks: same preprocessor-coupling tradeoff as the other wrapper files.
- Study notes: simplest of the strip/objcopy selector variants; behavior lives entirely in the included source.
