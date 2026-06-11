# Research: sources/binutils-gdb/libiberty/lrealpath.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/lrealpath.c`
- Purpose: canonical-path helper with more predictable fallback behavior than raw `realpath`.
- Important symbols/configuration: strategy order is fixed-buffer `realpath`, then `canonicalize_file_name`, then `pathconf`-sized `realpath`, then Windows-specific path APIs. If canonicalization fails, it often returns `strdup(filename)` instead of `NULL`.
- Dependencies/integration: depends on host feature macros and, on Windows, `GetFullPathName`, `GetFinalPathNameByHandle`, and `CreateFile`.
- Risks/study notes: semantics are intentionally forgiving rather than strict; failure to resolve may still yield a copied noncanonical input. Windows handling strips `//?/` prefixes and normalizes slashes, which is ABI-path-sensitive for tools comparing names.
