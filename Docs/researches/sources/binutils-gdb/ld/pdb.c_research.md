# Research: sources/binutils-gdb/ld/pdb.c

Source group: `group-000497-34f62d73d7ac`
Grouped report: `Docs/researches/groups/group-000497-34f62d73d7ac_research.md`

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
