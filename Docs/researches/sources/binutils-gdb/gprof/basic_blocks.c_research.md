# Research: sources/binutils-gdb/gprof/basic_blocks.c

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/basic_blocks.c`
- Purpose: handles basic-block profile records in `gmon.out`, emits block counts, prints per-block execution reports, and produces annotated source listings with line/block execution summaries.
- Important symbols/config: user-facing globals `bb_annotate_all_lines`, `bb_min_calls`, `bb_table_length`; core entry points `bb_read_rec`, `bb_write_blocks`, `print_exec_counts`, `print_annotated_source`; helpers `cmp_bb`, `cmp_ncalls`, `annotate_with_count`.
- Dependencies/integration: relies on `gmon_io_*`, `GMON_TAG_BB_COUNT`, `get_symtab`, `sym_lookup`, `Source_File`, `annotate_source`, selection tables `syms[INCL_*]/[EXCL_*]`, and `NBBS`-sized per-symbol block arrays.
- Risks/study notes: version-0 `gmon` parsing has legacy-format branches and string skipping; execution counts are ignored unless `line_granularity` is enabled; `Source_File->line` is temporarily repurposed to hold `Sym *`/aggregate nodes, so lifecycle and ownership matter; several prints assume `bfd_vma` fits `unsigned long`.
