# Research: sources/binutils-gdb/libiberty/filename_cmp.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/filename_cmp.c`
- Purpose: filesystem-aware filename compare/hash/equality helpers for libiberty hash tables and path logic.
- Important symbols/configuration: `filename_cmp`, `filename_ncmp`, `filename_hash`, `filename_eq`, `canonical_filename_eq`; behavior changes under `HAVE_DOS_BASED_FILE_SYSTEM` and `HAVE_CASE_INSENSITIVE_FILE_SYSTEM`.
- Dependencies/integration: uses `filenames.h`, `safe-ctype.h`, `libiberty.h`, and `lrealpath`. Hashing normalizes `\` to `/` and lowercases, matching the equality semantics.
- Risks/study notes: `canonical_filename_eq` allocates canonical paths and assumes `lrealpath` succeeds or returns a fallback string. Core compare functions do not resolve symlinks or normalize `.`/`..`; only spelling-level normalization is done.
