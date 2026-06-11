# Research: sources/elfutils/libdw/dwarf_getsrclines.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getsrclines.c`
This is the heavy line-table parser/cache. It decodes `.debug_line` headers for DWARF 2..5 (`read_line_header`), reads file/dir tables (`read_srcfiles`), executes the line-state machine (`read_srclines`), handles `DW_LNE_define_file`, NVIDIA extensions (`context`, `function_name`), sorts final rows by address, and caches `files+lines` per `debug_line_offset` in `dbg->files_lines_tree`. It is central to all source mapping APIs; main risks are format-version branching, many boundary/overflow checks, split-CU handling, and subtle guarantees like forcing the last row’s `end_sequence`.
