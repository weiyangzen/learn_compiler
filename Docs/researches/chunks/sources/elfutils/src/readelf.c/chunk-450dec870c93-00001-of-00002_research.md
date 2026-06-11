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
