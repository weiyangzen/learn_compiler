# Research: sources/elfutils/tests/get-files-define-file.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/get-files-define-file.c`
Purpose: verifies that `DW_LNE_define_file` entries are not surfaced by `dwarf_getsrcfiles` until the line program is actually loaded. Important symbols: `print_dirs_and_files` dumps include dirs and filenames; `dwarf_nextcu` only inspects the first CU; explicit check of `die->cu->lines == NULL` asserts lazy line loading. Dependencies: public `libdw` plus internal `../libdw/libdwP.h` to inspect CU internals. Integration role: regression test for file-table lifetime and post-`dwarf_getsrclines` expansion behavior. Risks/study notes: tightly coupled to internal `Dwarf_Die`/CU layout, assumes at least one filename argument, and only covers the first CU.
