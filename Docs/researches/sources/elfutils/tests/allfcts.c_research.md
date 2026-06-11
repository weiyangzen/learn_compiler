# Research: sources/elfutils/tests/allfcts.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/allfcts.c`
- Purpose: iterates all function DIEs in each CU and prints `decl_file:decl_line:name`.
- Important symbols: `cb` is the `dwarf_getfuncs` callback; `setup_alt` wires in GNU debugaltlink alternate debug info via `dwelf_dwarf_gnu_debugaltlink`, `dwarf_begin`, `dwarf_setalt`.
- Dependencies: direct `libdw` and `libdwelf`, plus `elf_cntl(..., ELF_C_FDREAD)` to detach alt-file lifetime from the FD.
- Integration role: tests function enumeration and alternate-debug-file plumbing.
- Risks: callback returns `DWARF_CB_ABORT` intentionally, so caller must loop with returned offset; output quality depends on declaration attributes existing.
- Study notes: the alt-debug path is the interesting part here; the function iteration itself is straightforward.
