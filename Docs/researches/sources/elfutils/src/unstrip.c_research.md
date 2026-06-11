# Research: sources/elfutils/src/unstrip.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/src/unstrip.c`
- Purpose: implements `unstrip`, which recombines a stripped ELF with separate debug/symbol data, or lists module/build-id information through `libdwfl`.
- Important symbols: `parse_opt` enforces CLI mode split between explicit files and DWFL-discovered modules; `copy_elf` clones ELF structure; `copy_elided_sections` is the core merge path; `adjust_relocs`/`adjust_all_relocs` rewrite relocations after symbol-table rewriting; `find_alloc_sections_prelink` handles prelink-shifted layouts; `check_symtab_section_symbols` and `add_new_section_symbols` repair section-symbol coverage.
- Dependencies: heavy use of `libelf/gelf`, `libdwfl`, `libdwelf` string-table helpers, `libeu` error/xmalloc helpers, and GNU `argp`. The code assumes ELF layout knowledge, section-header rewriting, symbol remapping, and optional relocation of ET_REL via DWFL.
- Integration role: this is a high-risk ABI/tooling utility in elfutils; it sits between stripped binaries, debug companions, and DWFL module discovery, and must preserve program headers, section links, symbol indices, hash/version tables, and layout well enough for downstream debuggers/readers.
- Risks: many `/* XXX */` places skip `SHT_SYMTAB_SHNDX`/`SHN_XINDEX` companion-data handling; prelink repair is heuristic and special-cases `.bss/.dynbss`, `.plt`, REL vs RELA conversions; symbol dedup/remap correctness is critical because relocation/group/hash/versym tables are mutated in place; manual layout and in-place editing can be fragile if assumptions about offsets or dirty data are wrong.
- Study notes: read `copy_elided_sections` as the main algorithm, then the symbol-merge pipeline (`collect_symbols` → sort/dedup → rewrite symtab → adjust relocs). The DWFL path mostly wraps file selection and ET_REL relocation policy.
