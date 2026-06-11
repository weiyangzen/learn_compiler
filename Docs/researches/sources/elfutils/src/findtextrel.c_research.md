# Research: sources/elfutils/src/findtextrel.c

Source group: `group-004719-2ee61976bf7a`
Grouped report: `Docs/researches/groups/group-004719-2ee61976bf7a_research.md`

## `sources/elfutils/src/findtextrel.c`
- Purpose: `findtextrel` diagnoses which source file or function likely caused text relocations in a DSO/PIE.
- Important symbols/configuration: CLI options set `rootdir` and `debuginfo_root`; `process_file` verifies `ET_DYN`, scans `SHT_DYNAMIC` for `DT_TEXTREL`/`DF_TEXTREL`, gathers read-only `PT_LOAD` ranges, opens DWARF, then walks `SHT_REL`/`SHT_RELA`; `check_rel` maps a relocation address to a DWARF line or falls back to nearby symbols.
- Dependencies: public `libelf/gelf` plus `libdw`; tree dedup uses `tsearch`/`tfind`; optional debuginfo lookup is manual, using a filesystem convention under `/usr/lib/debug` or `/usr/lib64/debug`.
- Integration role: this is a troubleshooting utility that complements `elflint`: instead of only saying text relocations exist, it tries to attribute them to source or symbol-level causes.
- Risks: only accepts `ET_DYN`; debuginfo path logic is architecture/host-layout dependent; dedup relies on pointer identity of returned source strings; fallback “nearest symbol” reporting is heuristic and can be ambiguous.
- Study notes: the critical path is short: detect textrel flag, collect non-writable load segments, then flag relocations whose target address falls inside those segments. DWARF is best-effort; symbol-table fallback is where most approximation happens.
