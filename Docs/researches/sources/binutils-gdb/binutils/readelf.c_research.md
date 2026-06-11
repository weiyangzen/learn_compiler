# Research: sources/binutils-gdb/binutils/readelf.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/binutils/readelf.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/binutils/readelf.c/chunk-967200eda48a-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/binutils/readelf.c/chunk-967200eda48a-00002-of-00003_research.md` |
| 3 | 524288-685346 | `Docs/researches/chunks/sources/binutils-gdb/binutils/readelf.c/chunk-967200eda48a-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-967200eda48a-00001-of-00003`

## `sources/binutils-gdb/binutils/readelf.c`

Partial view of `readelf`’s main implementation. This chunk covers the front half of the standalone ELF inspector: core process state, CLI option parsing, safe file reads, header/section/program-header loading, relocation decoding/printing, and large architecture-specific name/flag decoders. The file explicitly avoids BFD and instead parses raw ELF structures itself so it can verify what the binary actually contains.

Purpose and integration role:
- Implements the top-level data-path from command-line switches to per-file parsing and formatted output.
- Builds a `Filedata` object as the per-input-file cache for ELF headers, section/program headers, string tables, dynamic tables, symbol tables, groups, and pending dump requests.
- Bridges generic ELF parsing with architecture-specific presentation through generated relocation-name helpers and many machine/OS-specific switch tables.
- Prepares later subsystems such as DWARF, CTF, SFrame, versioning, GOT dumping, section-group processing, and note processing; several entry points are declared here and completed later in the file.

Important symbols and configuration:
- `Filedata`: central mutable parse context; almost every helper reads or fills fields here.
- Global mode flags like `do_dynamic`, `do_syms`, `do_sections`, `do_reloc`, `do_debugging`, `do_got_section_contents`, `process_links`, `do_demangle`, `unicode_display`, `decompress_dumps`.
- `dump_data`, `dump_list_entry`, `request_dump_*()`: represent user-requested per-section dumps by index or name.
- `parse_args()`: maps CLI options to global flags and dump requests; `options[]` and `usage()` define the tool surface.
- `get_data()`: core bounded file reader with overflow, EOF, and seek validation.
- `process_file_header()`, `process_program_headers()`, `process_section_headers()`: main staged loaders/printers for ELF metadata.
- `slurp_rel_relocs()`, `slurp_rela_relocs()`, `dump_relr_relocations()`, `dump_relocations()`: relocation ingestion and display, including REL/RELA/RELR support.
- `get_dynamic_type()`, `get_segment_type()`, `get_section_type_name()`, `get_machine_name()`, `get_machine_flags()`: large presentation tables for ABI-specific decoding.
- `print_symbol_name()`, `printable_string()`: output sanitization and formatting, including demangling and Unicode/control-character handling.

Dependencies visible in this chunk:
- Binutils/BFD-facing headers: `bfd.h`, `elf/common.h`, `elf/external.h`, `elf/internal.h`, `elf-attrs.h`, `bucomm.h`, `elfcomm.h`.
- Debug/metadata subsystems: `dwarf.h`, `ctf-api.h`, `sframe-api.h`, `demangle.h`, `demanguse.h`.
- Compression libraries: `zlib.h`, optional `zstd.h`.
- Optional `msgpack.h`.
- Architecture ELF headers under `elf/*.h`; with `RELOC_MACROS_GEN_FUNC` they auto-generate helpers like `elf_mips_reloc_type()`.
- `libiberty`, `getopt`, `safe-ctype`, `filenames` for utilities and CLI behavior.

Notable implementation details:
- `BFD64` is forced so one build can parse both 32-bit and 64-bit ELF.
- Parsing is careful about malformed inputs: size overflows, truncated files, invalid `sh_entsize`, bogus `sh_link`/`sh_info`, oversized tables, and special extended section indices (`SHN_XINDEX`, `PN_XNUM`) are handled explicitly.
- Many architecture quirks are embedded directly:
  - MIPS little-endian `r_info` reordering in 64-bit relocations.
  - MSP430X relocation selection.
  - PIE detection via `DT_FLAGS_1`/`DF_1_PIE`.
  - OS/ABI-specific segment/section/dynamic-tag decoders.
  - Special-symbol filtering for AArch64 mapping/tag symbols.
- Output is streaming `printf`-style rather than model-building, which keeps memory use modest but tightly couples parsing with presentation.

Risks and maintenance concerns:
- Heavy global state makes the implementation non-reentrant and order-sensitive.
- Many helpers return pointers to static buffers (`printable_string()`, `get_dynamic_type()`, `get_machine_name()`, etc.); safe for immediate printing, unsafe for long-lived/shared use.
- Architecture-specific switch tables are large and easy to drift out of sync with evolving ELF constants.
- Relocation/GOT collection uses shared globals (`all_relocations*`), so caller sequencing matters.
- This code is defensive, but it still relies on extensive hand-rolled binary parsing and manual format logic; regression risk is highest around uncommon ABIs, extended indexes, compressed sections, and RELR decoding.

Study notes:
- Best reading order in this chunk: `parse_args()` -> `Filedata` -> `get_data()` -> `process_file_header()` -> `get_program_headers()/process_program_headers()` -> `get_section_headers()/process_section_headers()` -> relocation helpers.
- Watch how “selection state” flows: CLI flags populate global booleans and `cmdline`/`dump_sects_byname`, then per-file `filedata->dump` is derived and consumed later.
- This is only a partial view: section-group processing starts here but is cut off, and later chunks likely contain symbol/version/note/debug dump execution paths.

### Chunk 2: `chunk-967200eda48a-00002-of-00003`

## `sources/binutils-gdb/binutils/readelf.c`

- **Purpose:** This chunk is the core of `readelf`’s higher-level content decoding. It covers section groups, relocations, processor-specific unwind tables, dynamic section parsing, versioning metadata, symbol table presentation, LTO symbol tables, relocation application for debug/section dumps, compressed-section expansion, and attribute parsing. It is effectively the “decode and print” layer built on top of generic ELF readers.

- **Key state and symbols:** Nearly every path is driven by `Filedata`, especially `file_header`, `section_headers`, `dynamic_section`, `dynamic_info[]`, `dynamic_symbols`, `dynamic_strings`, `version_info[]`, and per-file caches such as hash buckets/chains. Important entry points in this chunk are `process_relocs`, `process_unwind`, `process_dynamic_section`, `process_version_sections`, `process_symbol_table`, `process_section_contents`, `apply_relocations`, and `load_debug_section`. Helper structs here model decoded ABI payloads: `ia64_vms_dynfixup`, `ia64_vms_dynimgrela`, `ia64_unw_aux_info`, `hppa_unw_aux_info`, `arm_unw_aux_info`, `arm_section`, and `absaddr`.

- **Relocations:** `display_relocations()` and `process_relocs()` dispatch both section-based and dynamic relocations, with explicit support for `REL`, `RELA`, `RELR`, and PLT relocations. The code distinguishes relocation encoding via `rel_type_from_sh_type()` and the `dynamic_relocations[]` table, and feeds results into `dump_relocations()` / `dump_relr_relocations()`. `apply_relocations()` is the important mutation path used for debug/section dumps: it loads the relocation section, classifies target-specific relocation sizes via many `is_*_reloc()` helpers, resolves symbols, and patches bytes in-place. This is ABI-sensitive code, not generic ELF logic.

- **Target-specific relocation handling:** `target_specific_reloc_handling()` contains stateful special cases for LoongArch, MSP430, MN10300, and RL78, mainly for symbol-difference and ULEB128 encodings that cannot be expressed by the generic relocation applier. The static saved-state variables make this logic per-call-sequence sensitive; correctness depends on relocations arriving in the expected order and on the end-of-section reset call with `reloc == NULL`.

- **Unwind decoding:** `process_unwind()` selects handlers by `e_machine`. The IA-64 path reconstructs unwind table entries, applies `R_IA64_SEGREL*` relocations, matches associated unwind info sections, and decodes instruction streams using `unw_decode()` from `unwind-ia64.h`. The HPPA path parses fixed-width table records and applies `R_PARISC_SEGREL*` relocations. The ARM/TI C6000 path is more involved: `get_unwind_section_word()` caches section contents and relocations, resolves `PREL31` entries, and `decode_arm_unwind*()` / `decode_tic6x_unwind*()` interpret compact EHABI-style bytecode. `find_symbol_for_address()` is the common symbol-name resolver used to annotate unwind entries.

- **Dynamic section parsing:** `get_32bit_dynamic_section()`, `get_64bit_dynamic_section()`, and `process_dynamic_section()` convert raw `DT_*` entries into internal state, then pretty-print machine-specific values. This chunk has notable machine branches for AArch64, MIPS, PA-RISC, and IA-64 OpenVMS. It also derives dynamic symbol/string tables from `DT_SYMTAB`, `DT_SYMENT`, `DT_STRTAB`, `DT_STRSZ`, `DT_HASH`, and `DT_GNU_HASH`, including MIPS `DT_MIPS_XHASH` compatibility. `get_num_dynamic_syms()` is especially important because it reconstructs symbol counts from SYSV/GNU hash structures rather than section headers.

- **Symbols and versions:** `print_symbol()` is the main formatter for both normal and dynamic symbols. It uses `get_symbol_type()`, `get_symbol_binding()`, `get_symbol_visibility()`, machine-specific `get_symbol_other()`, and `get_symbol_version_string()` to combine ELF metadata with version definitions/requirements. `process_version_sections()` decodes `SHT_GNU_verdef`, `SHT_GNU_verneed`, and `SHT_GNU_versym`, with many overflow/bounds guards when walking auxiliary chains.

- **LTO support:** `display_lto_symtab()` parses `.gnu.lto_.symtab.*` sections plus optional `.gnu.lto_.ext_symtab.*` companions. The parser is ad hoc and explicitly notes that the format is not formalized. It reads NUL-terminated name/comdat strings followed by compact records, then prints inferred kind/visibility/type via `get_lto_kind()`, `get_lto_visibility()`, and `get_lto_sym_type()`.

- **Section dump / debug integration:** `process_section_contents()` routes requested dumps to bytes, strings, relocations, debug interpreters, or CTF. `maybe_expand_or_relocate_section()` is the critical bridge: it optionally decompresses `SHF_COMPRESSED` or legacy `"ZLIB"` sections, then optionally applies relocations before dumping. `load_specific_debug_section()` and `load_debug_section()` do the same for DWARF-like debug sections, preserving relocation info in `debug_displays[]`. Compile-time feature gates here include `SUPPORT_DISASSEMBLY`, `ENABLE_LIBCTF`, `HAVE_ZSTD`, `HAVE_LIBDEBUGINFOD`, and `HAVE_MBSTATE_T`.

- **Dependencies visible in this chunk:** heavy reliance on local helpers/macros such as `get_data`, `byte_get`, `byte_put`, `offset_from_vma`, `get_elf_symbols`, `get_symtab`, `slurp_rel_relocs`, `slurp_rela_relocs`, `print_vma`, `printable_section_name`, `valid_dynamic_name`, `get_dynamic_name`, `find_section`, `find_section_by_name`, `find_section_by_address`, `find_cu_tu_set`, `warn`, `error`, `_()`, `ngettext()`, and machine relocation name helpers like `elf_arm_reloc_type()` / `elf_ia64_reloc_type()` / `elf_hppa_reloc_type()`.

- **Risk areas:** this code is extremely fuzz-targeted and therefore full of defensive checks; many branches exist solely to avoid OOB reads, integer overflow, malformed chain walks, corrupt compressed sizes, bad relocation offsets, or invalid symbol indexes. The biggest fragility points are stateful relocation special cases, ABI-specific magic numbers in relocation classifiers, hand-walked variable-length metadata (`verdef`, `verneed`, LTO tables, EHABI bytecode), and places where section/program-header inconsistencies can silently degrade output rather than fail hard.

- **Study notes:** if you are tracing behavior, follow the flow `process_* -> get_data/slurp_* -> decode/print`. For unwind and relocation issues, start from `process_unwind()` or `apply_relocations()` and then inspect the machine-specific classifier/helper used by the current `e_machine`. For dynamic/symbol/version output, the important link is that `process_dynamic_section()` populates caches consumed later by `process_symbol_table()`, `process_syminfo()`, and `process_version_sections()`.

### Chunk 3: `chunk-967200eda48a-00003-of-00003`

## `sources/binutils-gdb/binutils/readelf.c` (partial chunk)

This chunk is the back half of `readelf`’s ELF inspection engine. It is mostly output-side logic: decoding architecture-specific object attributes, dumping GOT/PLT state, parsing ELF notes, handling archives/thin archives, opening/closing files, and driving the full per-file workflow from `main()` down through `process_file()`, `process_archive()`, and `process_object()`.

- Purpose:
  - Decode and print ELF metadata that is not covered by generic header/section readers: arch attributes (`process_attributes`, `process_attributes_v2`), MIPS-specific ABI/GOT structures (`process_mips_specific`), `.got*` contents with relocation annotations (`process_got_section_contents`), ELF notes (`process_notes_at`, `process_note`, `print_gnu_note`, `print_core_note`, etc.), and archive member traversal (`process_archive`).
  - Provide the top-level control flow for the standalone `readelf` executable (`main`, `process_file`, `open_file`, `get_file_header`, `free_filedata`).

- Important symbols and configuration:
  - Attribute decoders:
    - `display_msp430_attribute`, `display_msp430_gnu_attribute`, `display_riscv_attribute`, `display_csky_attribute`.
    - AArch64 v2 attribute pipeline: `known_subsections`, `oav2_identify_subsection`, `oav2_identify_tag`, `elf_parse_attrs_subsection_v2`, `process_attributes_v2`, `display_aarch64_attribute`.
    - Generic attribute drivers: `process_attributes`, `display_public_gnu_attributes`, `display_generic_attribute`, `process_arch_specific`.
  - MIPS/GOT:
    - `process_mips_specific`, `print_mips_got_entry`, `print_mips_pltgot_entry`, `print_mips_ases`, `print_mips_isa_ext`, `get_mips_reg_size`.
    - `process_got_section_contents` and `display_elf_relocation_at` connect raw GOT entries to already-collected relocation records.
  - Notes:
    - Type-name helpers: `get_note_type`, `get_gnu_elf_note_type`, `get_*_note_type` for V850, FreeBSD, NetBSD, OpenBSD, QNX, IA64/VMS, SystemTap, AMDGPU.
    - Printers/decoders: `print_gnu_property_note`, `print_gnu_note`, `print_core_note`, `print_stapsdt_note`, `print_v850_note`, `print_qnx_note`, `print_amdgpu_note`.
    - GNU build-attribute support is stateful: `ba_cache`, `get_symbol_for_build_attribute`, `print_gnu_build_attribute_name`, `print_gnu_build_attribute_description`.
    - Section/segment walkers: `process_notes_at`, `process_note_sections`, `process_corefile_note_segments`, `process_notes`.
  - File/archive lifecycle:
    - `get_file_header` sets `byte_get`/`byte_put` and `is_32bit_elf` from `e_ident`.
    - `free_filedata`, `close_file`, `open_file`, `open_debug_file`.
    - `process_object` is the main pipeline for one ELF object; `process_archive` iterates regular and thin archives; `process_file` dispatches archive vs ELF; `main` parses args and loops files.
  - Build/config knobs visible in this chunk:
    - Runtime globals: `do_arch`, `do_notes`, `do_got_section_contents`, `do_wide`, `do_follow_links`, `process_links`, `show_name`, `check_all`.
    - Compile-time guards: `HAVE_MSGPACK` for AMDGPU metadata decoding, `SUPPORT_DISASSEMBLY` for disassembler callbacks.

- Dependencies and integration role:
  - This code depends heavily on helpers/types defined earlier in `readelf.c` or adjacent binutils headers: `Filedata`, `Elf_Internal_*` structs, `READ_ULEB`, `BYTE_GET`, `byte_get`, `get_data`, `get_section_contents`, `find_section*`, `print_symbol_name`, `print_vma`, `apply_relocations`, `slurp_rel[a]_relocs`, `load_separate_debug_files`, and many ELF/ABI constants.
  - Integration-wise, this is the final reporting/orchestration layer for the tool. Earlier code populates `Filedata`; this chunk decides what else to load, how to interpret it per architecture/owner, and how to present it.

- Risks visible in the chunk:
  - `process_got_section_contents` defines 64-bit GOT entries as `struct got64 { unsigned char bytes[4]; }`, then reads them with `BYTE_GET`; if `BYTE_GET` uses `sizeof(field)`, this would truncate 64-bit GOT values.
  - `print_gnu_build_attribute_description` uses static state (`global_offset/global_end/func_offset/func_end`) and does not visibly reset it per file, so cross-file runs could leak previous note ranges into later output.
  - `process_object` mutates global mode flags (`do_unwind`, `do_version`, `do_dump`, `do_arch`, `do_syms`, `do_dyn_syms`, `do_reloc`) after failures; if multiple files are processed in one invocation, one damaged file can affect later files.
  - Much of the parser is pointer/length arithmetic over hostile input. The code adds many corruption checks, but this remains the highest-risk surface for off-by-one and truncation bugs.
  - Archive handling is complex, especially thin archives plus nested archives; name/origin bookkeeping is a likely regression area.

- Study notes:
  - Read `process_object` first to understand the execution order; almost every other function in the chunk hangs off that pipeline.
  - For attributes, compare `process_attributes` vs `process_attributes_v2`: the former is old subsection/tag decoding, the latter is named-subsection/object-attributes v2 decoding.
  - For notes, `process_notes_at` is the generic walker and `process_note` is the dispatch table; the individual `print_*_note` functions are mostly format-specific leaf decoders.
  - For MIPS, `process_mips_specific` combines three concerns: ABI flags, SGI/MIPS dynamic metadata, and GOT/PLT table dumping.
  - `main` is thin; most CLI behavior is driven by globals set by `parse_args`, then consumed throughout this chunk.
