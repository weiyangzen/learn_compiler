# Research: sources/elfutils/src/readelf.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/elfutils/src/readelf.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/elfutils/src/readelf.c/chunk-450dec870c93-00001-of-00002_research.md` |
| 2 | 262144-403214 | `Docs/researches/chunks/sources/elfutils/src/readelf.c/chunk-450dec870c93-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-450dec870c93-00001-of-00002`

## `sources/elfutils/src/readelf.c`

**Purpose:** Implements the `elfutils` `readelf` command: a human-readable ELF/DWARF/archive inspection tool. This chunk covers CLI option parsing, file/module setup through `libdwfl`, ELF header/section/program-header printing, dynamic/relocation/symbol/version/hash/attribute handling, and the first large part of DWARF dumping.

**Important Symbols And Configuration:**  
`options` defines user-visible modes such as `--all`, `--file-header`, `--section-headers`, `--program-headers`, `--dynamic`, `--relocs`, `--symbols`, `--dyn-syms`, `--debug-dump`, `--hex-dump`, `--strings`, `--archive-index`, `--use-dynamic`, `--decompress`, `--elf-section`, and `--dwarf-skeleton`. Global booleans such as `print_file_header`, `print_section_header`, `print_relocations`, `print_debug_sections`, `use_dynamic_segment`, and `print_unresolved_addresses` drive later processing. `enum section_e` is a DWARF dump bitmask for `.debug_*`, `.eh_frame`, `.gdb_index`, and index sections. Optional concurrency support is gated by `USE_LOCKS` and `-C`, with defaults derived from CPU affinity and file descriptor limits.

**Core Flow:**  
`main` initializes locale/gettext, parses args, calls `elf_version`, then opens each file and calls `process_file`. `process_file` optionally extracts a nested ELF from `--elf-section`, handles archive-index-only mode, creates a `Dwfl` via `create_dwfl`, then iterates modules with `dwfl_getmodules`. `process_elf_file` obtains `Elf`, `GElf_Ehdr`, and an `Ebl` backend, computes global `shnum`/`phnum`, optionally reopens a “pure” ELF handle to avoid `libdwfl` relocation/decompression side effects, then dispatches the requested printers.

**ELF Printers:**  
`print_ehdr`, `print_shdr`, and `print_phdr` print the ELF header, section headers, compression metadata, flags, program headers, interpreter path, RELRO/RO mapping, and section-to-segment mapping. `print_dynamic` and `handle_dynamic` inspect `PT_DYNAMIC`/`SHT_DYNAMIC`, including string-valued tags and dynamic flags. `print_relocs` dispatches to REL, RELA, and RELR handlers. `print_symtab`, `handle_symtab`, `handle_dynamic_symtab`, and `process_symtab` print symbol tables, including dynamic-segment reconstruction when `--use-dynamic` is enabled. Versioning is handled by `print_verinfo`, `handle_verneed`, `handle_verdef`, and `handle_versym`.

**DWARF Handling:**  
The chunk defines many DWARF name-mapping helpers using `known-dwarf.h` macro tables. `print_dwarf_addr` resolves addresses through `dwfl_module_addrinfo` and relocation information unless disabled. `get_debug_elf_data` prefers relocated DWARF section data from `Dwarf`, falling back to section data with decompression. `print_ops` decodes DWARF location expressions. `print_debug_abbrev_section`, `print_debug_addr_section`, `print_debug_aranges_section`, `print_debug_rnglists_section`, `print_debug_ranges_section`, `print_debug_frame_section`, and `print_debug_units` implement detailed DWARF section dumping. `attr_callback` is central: it prints DIE attributes and records list/base offsets for later `.debug_loc`, `.debug_ranges`, `.debug_addr`, `.debug_rnglists`, and `.debug_str_offsets` interpretation.

**Dependencies:**  
Heavy use of `libelf`/`gelf` for ELF access, `libdw` for DWARF parsing, `libdwfl` for modules/relocations/address resolution, `libebl` for machine-specific names and register/attribute decoding, and `libdwelf` helpers for compressed sections and machine strings. It also depends on project internals such as `libelfP.h`, `libeblP.h`, `libdwP.h`, `libdwflP.h`, `memory-access.h`, `system.h`, and gettext wrappers.

**Integration Role:**  
This file is the command frontend tying together elfutils’ lower-level libraries. It exercises ABI-sensitive readers for ELF headers, dynamic tags, relocations, symbol/version tables, GNU/System V hash tables, architecture attributes, DWARF units, frame info, location expressions, and range/address lists. It also serves as a practical integration point for backend-specific `Ebl` naming/decoding behavior.

**Risks And Edge Cases Visible:**  
The code parses hostile binary data, so bounds checks are frequent but must remain exact. Several areas are especially sensitive: raw dynamic-segment reconstruction, GNU hash-derived symbol counts, version aux-table sizing, compressed-section mutation, archive member reopening, DWARF list pointer bookkeeping, and PC-relative frame encodings. The `--elf-section` temporary-file path creates an unlinked file descriptor and has error paths that require careful fd cleanup. Many routines rely on global state (`shnum`, `phnum`, option flags, listptr tables), so concurrency or reentrancy would be risky outside the intended command-line flow.

**Study Notes:**  
Read this file as a dispatcher plus many format-specific decoders. Start with `parse_opt -> process_file -> create_dwfl -> process_elf_file`, then follow one feature flag at a time. For ABI/tooling study, the highest-value paths are `print_phdr`, `handle_dynamic`, relocation handlers, `process_symtab`, `handle_dynamic_symtab`, `print_debug_frame_section`, and `attr_callback`. The chunk ends mid-`print_form_data`, so later DWARF line/form dumping logic is only partially visible here.

### Chunk 2: `chunk-450dec870c93-00002-of-00002`

## `sources/elfutils/src/readelf.c`

This chunk implements much of `readelf`’s DWARF, exception-frame, GDB index, core-note, and raw section dumping logic. It is a low-level binary inspection implementation built around manual parsing of ELF/DWARF byte streams with careful bounds checks, endian-aware unaligned reads, and formatted textual output.

**Purpose and Major Functionality**

- `print_debug_line_section` decodes raw `.debug_line` data unless `decodedline` selects the higher-level decoded path.
  - Handles DWARF line table versions 2 through 5.
  - Parses headers, directory tables, file tables, special opcodes, standard opcodes, and extended opcodes.
  - Supports DWARF5 content/form tables plus NVIDIA line extensions such as `DW_LNE_NVIDIA_inlined_call` and `DW_LNE_NVIDIA_set_function_name`.
  - Uses `run_advance_pc` through the `advance_pc` macro to implement DWARF line-machine address/op-index advancement.

- `print_debug_loclists_section` parses DWARF5 `.debug_loclists`.
  - Reads unit headers, offset tables, base addresses, list entries, indexed addresses, and location expressions.
  - Handles encodings such as `DW_LLE_base_addressx`, `DW_LLE_startx_endx`, `DW_LLE_startx_length`, `DW_LLE_offset_pair`, `DW_LLE_default_location`, `DW_LLE_start_end`, and GNU view pairs.
  - Integrates with known CU/list pointer tracking to resolve base addresses and associated CUs.

- `print_debug_loc_section` parses legacy `.debug_loc`.
  - Handles address-pair based lists, base-address selection entries, GNU locviews, and GNU DebugFission split-unit encodings.
  - Uses CU metadata when available to determine address size, offset size, and indexed address resolution.

- `print_debug_macinfo_section` and `print_debug_macro_section` decode macro information.
  - `.debug_macinfo` handles legacy `DW_MACINFO_*` opcodes.
  - `.debug_macro` handles DWARF4 GNU extension and DWARF5 macro headers, flags, optional `.debug_line` offsets, vendor opcode tables, direct strings, `strp`, `strx`, supplementary forms, and imports.
  - Both use `struct mac_culist` to associate macro entries with CU/source file context.

- `print_debug_pubnames_section`, `print_pubnames`, `print_debug_str_section`, and `print_debug_str_offsets_section` print DWARF public names and string-related sections.
  - `.debug_str` and `.debug_line_str` are dumped as NUL-terminated strings.
  - `.debug_str_offsets` supports DWARF5 headers and split-DWARF/GNU DebugFission cases without headers.

- `print_debug_frame_hdr_section` parses `.eh_frame_hdr`.
  - Reads EH pointer encodings, FDE count, and the search table for the common `DW_EH_PE_datarel | DW_EH_PE_sdata4` case.
  - Other table encodings are visibly not implemented in this chunk.

- `print_debug_exception_table` parses `.gcc_except_table`.
  - Handles LPStart, TType, call-site table, action table, and type table.
  - Uses DWARF exception handling pointer encodings and LEB128 parsing.

- `print_gdb_index_section` parses `.gdb_index` versions 4 through 9.
  - Prints CU list, TU list, address list, symbol table, symbol kinds/static/global markers, and v9 shortcut table for main function metadata.
  - Forces little-endian parsing via a dummy `Dwarf` object because `.gdb_index` is defined little-endian.

- `print_cu_index_section` parses `.debug_cu_index` and `.debug_tu_index`.
  - Supports versions 2, 5, and 6.
  - Handles DWARF64 offset-size flag in version 6.
  - Prints offset and size tables keyed by DWO ID or TU signature.

- `print_debug` orchestrates debug-section printing.
  - Gets a `Dwarf` context from `dwfl_module_getdwarf`.
  - Handles split DWARF `.dwo` files and optional/derived skeleton files.
  - Scans ELF sections and dispatches recognized debug-related sections through `schedule_job`.
  - Resets global list-pointer tracking after processing.

- Core note handling is implemented through:
  - `print_core_item`
  - `convert`
  - `handle_core_item`
  - `handle_core_items`
  - `handle_core_register`
  - `handle_core_registers`
  - `handle_auxv_note`
  - `handle_siginfo_note`
  - `handle_file_note`
  - `handle_core_note`
  - `handle_notes_data`
  - `handle_notes`
  These decode ELF core notes, auxiliary vectors, signal info, mapped file lists, backend-described core items, and register sets.

- Raw section output helpers:
  - `hex_dump`
  - `dump_data_section`
  - `print_string_section`
  - `for_each_section_argument`
  - `dump_data`
  - `dump_strings`
  - `print_strings`
  - `dump_archive_index`

**Important Symbols and Configuration**

- Global flags referenced in this chunk include:
  - `decodedline`
  - `print_unresolved_addresses`
  - `print_debug_sections`
  - `implicit_debug_sections`
  - `print_decompress`
  - `dwarf_skeleton`
  - `do_not_close_dwfl`
  - `max_threads`
  - `notes_section`
  - `shnum`
  - `phnum`
  - section argument lists such as `dump_data_sections` and `string_sections`

- Section bitmasks used by `print_debug` include visible names such as:
  - `section_info`
  - `section_line`
  - `section_loc`
  - `section_str`
  - `section_ranges`
  - `section_frame`
  - `section_exception`
  - `section_gdb_index`
  - `section_cu_index`

- The `debug_sections[]` dispatch table is central integration configuration. It maps section names to bitmasks and printer functions, including compressed `.zdebug*`, `.dwo`, and `.gnu.debuglto_` variants.

- `job_data` and `schedule_job` provide optional threaded section printing when `USE_LOCKS` and `max_threads > 1` are enabled.

**Dependencies**

This code depends heavily on elfutils/libdw/libdwfl/libebl style APIs and DWARF/ELF constants:

- ELF access:
  - `Elf`, `Elf_Scn`, `Elf_Data`, `GElf_Ehdr`, `GElf_Shdr`, `GElf_Phdr`
  - `elf_nextscn`, `elf_getdata`, `elf_rawdata`, `elf_getdata_rawchunk`
  - `gelf_getshdr`, `gelf_getphdr`, `gelf_getnote`
  - `elf_getshdrstrndx`, `elf_strptr`, `elf_compress`, `elf_compress_gnu`
  - archive APIs: `elf_getarsym`, `elf_rand`, `elf_begin`, `elf_getarhdr`

- DWARF/libdw:
  - `Dwarf`, `Dwarf_CU`, `Dwarf_Die`, `Dwarf_Attribute`
  - `dwarf_nextcu`, `dwarf_get_units`, `dwarf_cu_info`, `dwarf_cu_die`
  - `dwarf_attr`, `dwarf_formudata`, `dwarf_getsrcfiles`, `dwarf_filesrc`
  - `dwarf_getstring`, `dwarf_getpubnames`
  - form/name helpers such as `dwarf_form_name`, `dwarf_line_content_description_name`, `dwarf_loc_list_encoding_name`

- DWFL:
  - `Dwfl`, `Dwfl_Module`
  - `dwfl_module_getdwarf`, `dwfl_module_info`, `dwfl_getmodules`, `dwfl_end`

- Backend abstraction:
  - `Ebl`
  - `Ebl_Core_Item`
  - `Ebl_Register_Location`
  - `ebl_core_note`, `ebl_auxv_info`, `ebl_register_info`
  - `ebl_core_note_type_name`, `ebl_object_note_type_name`, `ebl_object_note`

- Local helpers visible by use but not defined in this chunk:
  - `get_debug_elf_data`
  - `print_decoded_line_section`
  - `print_form_data`
  - `print_ops`
  - `print_dwarf_addr`
  - `read_encoded`
  - `get_uleb128`, `get_sleb128`
  - `sort_listptr`, `listptr_cu`, `listptr_attr`, `next_listptr_offset`, `skip_listptr_hole`
  - `get_indexed_addr`
  - `split_dwarf_cu_base`
  - `str_offsets_base_off`
  - `reset_listptr`

**Integration Role**

This chunk is a central output backend for `readelf` debug and note inspection. It does not merely call libdw high-level decoders; many sections are decoded manually from raw bytes so the tool can show the on-disk representation. The code integrates:

- ELF section discovery.
- DWARF CU context discovery.
- Split-DWARF skeleton resolution.
- Optional threaded printing.
- Architecture-specific backend note/register formatting.
- Compression-aware raw dumping.
- Error-tolerant parsing of malformed binary data.

**Risks and Edge Cases**

- The code parses untrusted binary data; most routines include explicit bounds checks, but correctness depends on every LEB128/read helper respecting end pointers.
- `print_debug_macro_section` has a suspicious vendor opcode condition:
  ```c
  opcode < DW_MACRO_lo_user || opcode > DW_MACRO_lo_user
  ```
  The second comparison likely intended `DW_MACRO_hi_user`; as written, only exactly `DW_MACRO_lo_user` can pass that range check.
- `print_cu_index_section` uses `read_4ubyte_unaligned` even in the `off_bytes == 8` offset table branch, storing into `uint64_t`; that looks inconsistent with DWARF64 offset reading.
- Some paths intentionally skip unsupported data rather than fully parse it, such as non-common `.eh_frame_hdr` table encodings.
- Several functions use `alloca` with sizes derived from counts or section-derived metadata. Some counts are bounded or asserted, but this remains worth studying for robustness.
- Pointer arithmetic over raw section data is pervasive; off-by-one behavior matters, especially around checks like `linep >= lineendp`, `linep > lineendp`, and `readp <= next_unitp - offset_size`.
- Split-DWARF handling includes an explicit “terrible hack” comment and may intentionally leak DWFL-owned memory via `do_not_close_dwfl`.
- Several error paths continue to the next unit/table rather than aborting the whole section, which is useful for diagnostics but can hide partial corruption.

**Study Notes**

- Start with `print_debug`; it is the dispatcher that explains when each section printer runs.
- Then study one parser at a time:
  - `.debug_line`: `print_debug_line_section`
  - DWARF5 locations: `print_debug_loclists_section`
  - legacy locations: `print_debug_loc_section`
  - macros: `print_debug_macro_section`
  - split indexes: `print_cu_index_section`
- Watch the recurring parser pattern:
  1. Get raw section data.
  2. Establish `readp` and end pointer.
  3. Read fixed header fields.
  4. Validate sizes/version/address-size.
  5. Decode variable entries.
  6. Print and recover on malformed units where possible.
- For ABI/binary-tooling relevance, the core-note path shows how elfutils delegates architecture-specific layouts to `Ebl` while keeping generic formatting and endian conversion in this file.
- The code is diagnostic-first: many routines prioritize producing readable partial output over building reusable parsed data structures.
