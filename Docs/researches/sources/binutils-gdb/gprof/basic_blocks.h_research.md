# Research: sources/binutils-gdb/gprof/basic_blocks.h

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/basic_blocks.h`
- Purpose: public interface for basic-block profiling support.
- Important symbols/config: exports the three option globals and functions `bb_read_rec`, `bb_write_blocks`, `bb_create_syms`, `print_annotated_source`, `print_exec_counts`.
- Dependencies/integration: header-level contract for other `gprof` units; it assumes `bool` and `FILE` are already available through broader project headers.
- Risks/study notes: `bb_create_syms` is declared but not shown here, so this header spans more implementation than the visible subset; useful as the minimal map of the basic-block feature surface.
