# Research: sources/bpf-next/scripts/gendwarfksyms/gendwarfksyms.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/gendwarfksyms.c`
- Purpose: CLI front-end for DWARF-based symbol version generation.
- Important symbols/config: global flags `debug`, `dump_dies`, `dump_die_map`, `dump_types`, `dump_versions`, `stable`, and `symtypes`. `usage()` documents `--stable` and `--symtypes`.
- Important flow: reads exported symbol names from stdin, then for each input ELF file opens it, reads symtab and kABI rules, creates an offline `Dwfl`, iterates compilation units via `process_cu()`, then calls `generate_symtypes_and_versions()` and `die_map_free()`.
- Dependencies/integration: uses libdwfl callbacks for offline analysis. `symbol_print_versions()` emits final `#SYMVER` lines; optional symtypes output is written to the user-specified file.
- Risks/study notes: all errors are fatal. Symbol input is a separate protocol over stdin, so caller/build integration must supply the correct export list before invoking the tool.
