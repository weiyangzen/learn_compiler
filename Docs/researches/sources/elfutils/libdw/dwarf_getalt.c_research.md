# Research: sources/elfutils/libdw/dwarf_getalt.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getalt.c`
Handles alternate DWARF object discovery from GNU `debugaltlink`: `__libdw_filepath` builds candidate paths, `find_debug_altlink` tries build-id and fallback paths, and `dwarf_getalt` memoizes the result under `main->dwarf_lock`. Dependencies include `dwelf_dwarf_gnu_debugaltlink`, `dwarf_begin`, ELF/libdw internal state, and filesystem syscalls. Integration role is enabling split/alternate debug data resolution; risks are path resolution assumptions (`/usr/lib/debug` only), build-id length limits, and the `(void *)-1` sentinel used to mean “already tried and failed”.
