# Research: sources/elfutils/config/known-dwarf.awk

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/config/known-dwarf.awk`
- Purpose: Generates macro lists of known DWARF constants from `libdw/dwarf.h`.
- Key symbols/configuration: Detects enum-set prefixes (`DW_TAG_*`, `DW_LANG_*`, etc.), accumulates values in associative array `DW`, sorts sets/elements, and emits `DWARF_ALL_KNOWN_DW_*` macro expansions while skipping `low_user`/`high_user` style extension sentinels.
- Dependencies/integration/risks: Used in maintainer workflows from `configure.ac` to regenerate `known-dwarf.h`. Integration role is compile-time metadata generation. Risk is text-format sensitivity: it assumes specific token shapes in `dwarf.h`, so header formatting changes can silently affect output.
