# Research: sources/bpf-next/scripts/genksyms/genksyms.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/genksyms/genksyms.c`
- Purpose: classic source-based symbol version generator that parses declarations, expands referenced types, and computes CRCs for exported symbols.
- Important symbols:
  - CRC logic: `partial_crc32()`, `crc32()`.
  - Symbol table: `find_symbol()`, `add_symbol()`, `add_reference_symbol()`.
  - Enum handling: `process_enum()` synthesizes implicit enumerator values.
  - Expansion/versioning: `expand_and_crc_sym()` recursively expands typedefs/enums/structs/unions; `export_symbol()` prints `#SYMVER`.
- CLI/config: supports debug, dump expanded defs, read reference file, dump types, preserve reference modversions, and warnings mode.
- Dependencies/integration: relies on yacc/flex parser entry `yyparse()` and shared token/type structures from `genksyms.h`. It is the older parallel to `gendwarfksyms`, but based on parsed source instead of DWARF.
- Risks/study notes: many behaviors are global and order-sensitive. The code explicitly notes that bad reference files can segfault in one expansion path. `-V` prints a version string but does not exit immediately.
