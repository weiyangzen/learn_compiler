# Research: sources/binutils-gdb/gprofng/src/StringBuilder.cc

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/StringBuilder.cc`
- Purpose: implements a mutable C-string builder modeled after Java’s `StringBuilder`, with append/insert/delete/search/format/output helpers.
- Important symbols/config: capacity growth is manual via `ensureCapacity()`/`expandCapacity()`; `sprintf()` and `appendf()` wrap `vsnprintf`; `toString()` returns a newly allocated NUL-terminated buffer; `toFile()`, `toFileLn()`, and `write()` output accumulated bytes.
- Dependencies/integration: depends on `libiberty` allocation helpers, `gp-defs.h`, and i18n macros; used widely for building messages, serialized settings, and human-readable annotations across gprofng.
- Risks/study notes: most APIs assume non-null input strings; `trimToSize()` allocates exactly `count` bytes, leaving no spare NUL unless the content already contains one; callers must free the `toString()` result, and several other files appear to treat those buffers with `delete`, which is a mismatch risk.
