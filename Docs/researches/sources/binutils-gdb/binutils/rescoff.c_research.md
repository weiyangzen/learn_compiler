# Research: sources/binutils-gdb/binutils/rescoff.c

Source group: `group-000162-12f4bb094aea`
Grouped report: `Docs/researches/groups/group-000162-12f4bb094aea_research.md`

## `sources/binutils-gdb/binutils/rescoff.c`
- Purpose: read and write Windows resources embedded in PE/COFF `.rsrc` sections.
- Important symbols: `read_coff_rsrc()`, recursive `read_coff_res_dir()`, `read_coff_data_entry()`, size prepass `coff_bin_sizes()`, directory/data builders `coff_to_bin()` and `coff_res_to_bin()`, plus `struct coff_write_info` for staged section layout.
- Dependencies: BFD/PE internals (`obj_pe`, `pe_data(...)->pe_opthdr.ImageBase`, section symbols, relocations), `windres` resource structs, and the binary codec in `resbin.c`.
- Integration role: backend that maps the internal resource tree to the PE resource directory format, string table area, resource data entries, actual resource blobs, and RVA relocations.
- Risks and study notes: write path is architecture-biased by compile-time `DLLTOOL_*` selection and otherwise falls back to an explicitly i386-specific default; RVA relocation handling is called out as target-sensitive; read path intentionally limits nesting depth to avoid malformed-resource recursion; resource objects again reference the loaded `.rsrc` buffer.
