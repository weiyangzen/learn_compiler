## `sources/binutils-gdb/ld/pdb.c`
Implements linker-side PDB emission for PE/COFF outputs. `create_pdb_file` is the entry point: it creates the PDB as a BFD archive, adds mandatory streams, then populates Info, DBI, TPI, IPI, `/names`, publics, symbol-record, and section-header streams.

Important symbols and flow:
- Local containers: `string_table`, `types`, `globals`, `source_files_info`, `public`.
- Stream builders: `add_stream`, `populate_info_stream`, `populate_type_stream`, `populate_dbi_stream`, `populate_publics_stream`, `populate_names_stream`, `create_section_header_stream`.
- CodeView parsers/remappers: `handle_debugt_section`, `handle_debugs_section`, `handle_type`, `parse_symbols`, `copy_filechksms`, `parse_inlinee_lines`, `remap_type`, `remap_symbol_type`.
- PE/arch helpers: `get_arch_number`, `target_processor`, `find_section_number`, `create_section_contrib_substream`.

Dependencies are heavy on BFD/COFF internals: archive streams are modeled as nested BFDs, `.debug$T`/`.debug$S` are read from input COFF objects, relocations are resolved with `bfd_coff_relocate_section`, and linker state comes from `coff_data (abfd)->link_info->input_bfds`. The file also depends on packed PDB/CodeView record layouts from `pdb.h`.

Integration role: this is post-link debug packaging. It deduplicates module-local CodeView type records into global TPI/IPI streams, rewrites per-module symbols/C13 data, synthesizes linker module records for `"dll stuff"`, and mirrors enough MSVC/PDB conventions for downstream tools like DIA/radare.

Risks and sharp edges:
- Very large amount of hand-parsed binary data with many truncation/alignment checks; unsupported record kinds are hard failures.
- Compatibility depends on exact wire layout and MSVC quirks, not just documented structures.
- `parse_inlinee_lines` appears to read the version field from `data + 8` even though the comment says the payload begins with a version `uint32_t`; that offset is worth validating.
- In `populate_type_stream`, skip-list emission compares `old_off / index_skip` against `len / index_skip` instead of the advancing `off`, which looks suspicious for index-offset generation.
- Global/public/type hashing mixes custom hash schemes, CRC32, and dedupe-by-record-bytes; subtle mismatches could break lookup behavior in consumers.

Study notes: follow the stream order from `create_pdb_file`, then focus on `handle_type` and `parse_symbols`; those two functions contain most of the CodeView normalization logic.

## `sources/binutils-gdb/ld/pdb.h`
Defines the ABI surface for the PDB writer: CodeView type/symbol constants, PDB stream constants, and packed on-disk structs used directly by `pdb.c` for parsing and serialization.

Important content:
- CodeView record IDs: `LF_*`, `S_*`, `DEBUG_S_*`.
- Stream/version constants: `PDB_STREAM_VERSION_VC70`, `PDB_STREAM_VERSION_VC140`, `TPI_STREAM_VERSION_80`, `DBI_STREAM_VERSION_70`, `CV_SIGNATURE_C13`.
- Hash/bucket constants: `TPI_FIRST_INDEX`, `NUM_TPI_HASH_BUCKETS`, `NUM_GLOBALS_HASH_BUCKETS`.
- Packed layout definitions for PDB headers, TPI/DBI/publics metadata, CodeView type records (`lf_*`) and symbol records (`datasym`, `procsym`, `pubsym`, etc.).

Dependencies are intentionally low-level: `sysdep.h`, `bfd.h`, and standard type headers. The file relies on `ATTRIBUTE_PACKED` to preserve Microsoft binary layouts.

Integration role: this header is effectively the schema for `pdb.c`. The implementation reads and writes these structs in-place with `bfd_getl*`/`bfd_putl*`, so field order and packing are binary-tooling-critical.

Risks:
- Any packing, field-size, or endianness mismatch breaks PDB interoperability.
- The header mirrors external formats by value, so drift from Microsoft/LLVM conventions is a compatibility risk.
- Many flexible-array structs are parsed from raw buffers; callers must validate lengths carefully.

Study notes: treat this as the reference map while reading `pdb.c`; the names align closely with Microsoft `cvinfo.h`/`dbi.h`/`gsi.h` terminology.

## `sources/binutils-gdb/ld/pe-dll.c`
Core PE/PEI DLL support implementation for GNU ld. It handles export table construction, base relocation section generation, DEF/`.drectve` processing, import-library generation, auto-export filtering, and auto-import/pseudo-reloc support.

Important symbols/configuration:
- Global knobs: `pe_dll_export_everything`, `pe_dll_exclude_all_symbols`, `pe_dll_kill_ats`, `pe_dll_stdcall_aliases`, `pe_dll_compat_implib`, `pe_dll_enable_reloc_section`, etc.
- Target description table: `pe_detail_list` with relocation numbers, arch tags, underscore policy, and default symbol filters.
- Export path: `process_def_file_and_drectve`, `generate_edata`, `fill_edata`, `fill_exported_offsets`.
- Reloc path: `generate_reloc`.
- Import/implib path: `make_head`, `make_tail`, `make_one`, `make_singleton_name_thunk`, `make_import_fixup_entry`, `make_runtime_pseudo_reloc`, `pe_process_import_defs`, `pe_dll_generate_implib`.
- Public entry points for ld emulations: `pe_dll_build_sections`, `pe_exe_build_sections`, `pe_dll_fill_sections`, `pe_exe_fill_sections`, `pe_implied_import_dll`.

Dependencies span BFD, COFF internals, linker expression/layout machinery, DEF file support, and platform PE constants. The code synthesizes temporary BFD objects and injects them back into the link with `add_bfd_to_link`.

Integration role: this is the PE linker’s export/import plumbing. It prepares synthetic `.edata`/`.reloc` contributors, decides what to export, builds import libraries, and patches in auto-import support before final layout is frozen.

Risks and notable behaviors:
- File-wide mutable globals make the implementation stateful and non-reentrant.
- Auto-import may intentionally force text writable (`config.text_read_only = false`, clears `WP_TEXT`).
- `generate_reloc` manually classifies relocation kinds by bitsize/rightshift and target-specific COFF numbers; unsupported cases error late.
- Import-library generation relies on synthetic object files and section ordering conventions like `.idata$2/$4/$5/$6/$7`.
- `pe_implied_import_dll` manually parses PE headers/exports instead of using higher-level BFD abstractions, so malformed binaries are a compatibility/safety edge.

Study notes: start with `pe_dll_build_sections`/`pe_dll_fill_sections` for phase ordering, then read `process_def_file_and_drectve` and `pe_process_import_defs` for symbol-policy behavior.

## `sources/binutils-gdb/ld/pe-dll.h`
Public header for the PE DLL helper layer. It exposes linker-global policy flags and the procedural API used by PE emulations.

Important items:
- Global mutable configuration flags for exporting, exclusions, stdcall aliasing, implib compatibility, long section names, and reloc-section emission.
- `exclude_type` enum for symbol/library/implib exclusions.
- API for target identification, DEF generation, implib generation, import-definition processing, DLL probing, section build/fill phases, auto-import scan/fixup, and long-section-name control.

Dependencies are `bfd.h`, `bfdlink.h`, and `deffile.h`; this is an ld-internal interface, not a standalone library boundary.

Integration role: binds emulation code to the PE DLL implementation in `pe-dll.c`. The API is phase-oriented: preprocess imports/exports, build synthetic sections, then fill them after layout.

Risks: almost all behavior is driven by global state rather than explicit context objects, so callers must set options in the right order and avoid cross-link contamination.

Study notes: compare this with `pep-dll.h`; the PE+ variant is mostly the same API under a different symbol namespace.

## `sources/binutils-gdb/ld/pep-dll-aarch64.c`
Thin architecture wrapper that instantiates the PE+ DLL implementation for AArch64 by defining `COFF_WITH_peAArch64` and textually including `pep-dll.c`.

Important configuration:
- `COFF_WITH_peAArch64` selects the corresponding COFF backend support before the shared implementation is compiled.

Integration role: produces a target-specific translation unit without duplicating the main DLL logic.

Risks: all behavior is inherited through macro inclusion, so backend selection and include ordering are the only real logic here.

Study notes: useful mainly to understand build-time specialization, not runtime behavior.

## `sources/binutils-gdb/ld/pep-dll-x86_64.c`
Same pattern as the AArch64 wrapper, but for x86-64 PE+ via `COFF_WITH_pex64` and inclusion of `pep-dll.c`.

Important configuration:
- `COFF_WITH_pex64` chooses the PE+ x86-64 COFF machinery.

Integration role: target-specific build wrapper for the shared PE+ DLL implementation.

Risks: same macro-include maintenance risks as the AArch64 wrapper.

Study notes: behavior differences live in `pe-dll.c` under `#ifdef pe_use_plus` and in target tables, not in this wrapper.

## `sources/binutils-gdb/ld/pep-dll.c`
Macro-renaming layer that reuses `pe-dll.c` for PE+ targets. It sets PE+ mode and remaps all exported globals/functions from `pe_*` to `pep_*` before including the shared source.

Important symbols/configuration:
- Defines `COFF_IMAGE_WITH_PE`, `COFF_WITH_PE`, and `pe_use_plus`.
- Renames global config/state (`pe_def_file` -> `pep_def_file`, etc.).
- Renames public entry points (`pe_dll_build_sections` -> `pep_dll_build_sections`, etc.).

Dependencies are entirely on `pe-dll.c`; this file exists to compile a second namespaced copy with PE+ semantics such as 64-bit import table sizes and different relocation handling.

Integration role: avoids source duplication while producing separate PE and PE+ implementations for the linker.

Risks:
- Textual inclusion plus macro renaming is fragile; any new symbol added to `pe-dll.c` must be mirrored here if it should be namespaced.
- Behavior differences are compile-time, so debugging requires remembering which macros are active in the included body.

Study notes: read this as build scaffolding. Real logic remains in `pe-dll.c`, with `#ifdef pe_use_plus` branches controlling PE+ behavior.

## `sources/binutils-gdb/ld/pep-dll.h`
PE+ namespaced public header matching `pe-dll.h`. It exposes the same API shape and configuration knobs, but under `pep_*` symbols.

Important items:
- Global flags such as `pep_dll_export_everything`, `pep_dll_compat_implib`, `pep_use_coff_long_section_names`, `pep_dll_enable_reloc_section`.
- `exclude_type` enum is repeated here for PE+ callers.
- Public APIs for target setup, DEF/implib processing, import fixups, DLL probing, and section build/fill phases.

Dependencies and integration are the PE+ analogue of `pe-dll.h`; callers can use the same conceptual workflow without colliding with 32-bit PE symbols.

Risks: duplicated API surface must stay synchronized with `pe-dll.h` and the macro-renamed implementation in `pep-dll.c`.

Study notes: use alongside `pep-dll.c` to track which PE+ entry points are surfaced to emulation code.
