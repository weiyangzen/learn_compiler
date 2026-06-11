# Research: sources/binutils-gdb/gdbsupport/format.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/format.h`
Declares the parsed-format model: `argclass`, `format_piece`, and `format_pieces`, plus the MinGW `USE_PRINTF_I64` configuration. Study note: `format_pieces` stores substrings in one NUL-separated buffer and iterates piece metadata, so callers need to use `piece_str()` rather than keep raw pointers across object lifetime changes.
