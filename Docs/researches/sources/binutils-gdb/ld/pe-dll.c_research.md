# Research: sources/binutils-gdb/ld/pe-dll.c

Source group: `group-000497-34f62d73d7ac`
Grouped report: `Docs/researches/groups/group-000497-34f62d73d7ac_research.md`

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
