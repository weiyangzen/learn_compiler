# Research: sources/binutils-gdb/gnulib/import/dirent.in.h

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/dirent.in.h`
Purpose: generated GNU-like `<dirent.h>` wrapper that can define `DIR`/`struct dirent`, declare/replace directory APIs, and fix deallocation annotations. Important controls are `@GNULIB_*@`, `@REPLACE_*@`, `_GL_ATTRIBUTE_DEALLOC`, and the C++ alias/warn macros. Integration role is the main directory API portability surface, including `closedir`, `opendir`, `readdir`, `dirfd`, `fdopendir`, `scandir`, and `alphasort`. Risk: build-time substitution drives which ABI names become `rpl_*`, and the header also coordinates internal hooks for kLIBC and mismatch-dealloc diagnostics.
