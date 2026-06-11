# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/sym-file-loader.h

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sym-file-loader.h`
Purpose: public interface for the mini loader. It forward-declares `struct library` and declares `load_shlib`, `unload_shlib`, `lookup_function`, and `get_text_addr`. Study note: clean separation lets `sym-file-main.c` stay focused on debugger interaction.
