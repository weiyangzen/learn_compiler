# Research: sources/elfutils/libdw/libdw.map

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/libdw.map`
Purpose: linker version script defining exported symbols and symbol-version history for `libdw`/`libdwfl`/`libdwelf` combined outputs. Important symbols/configuration: versions from `ELFUTILS_0.122` through `ELFUTILS_0.193[_EXPERIMENTAL]`, with explicit replacement comments for bug-compat wrappers and newly exported APIs like `dwarf_language`. Dependencies/integration: implementation files use `NEW_VERSION`, `OLD_VERSION`, `INTDEF`, `NEW_INTDEF` to match this map. Risks/study notes: adding or changing APIs requires coordinated updates across source annotations and this map; mis-versioning can create silent ABI regressions.
