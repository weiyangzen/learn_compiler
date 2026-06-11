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
