# Research: sources/binutils-gdb/libiberty/strndup.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/strndup.c`
- Purpose: fallback `strndup` that copies at most `n` bytes and always NUL-terminates.
- Important symbols/config: uses `strnlen`, allocates `len + 1`, writes `result[len] = '\0'`, then `memcpy`s `len` bytes.
- Dependencies/integration/risks/study notes: depends on `strnlen`, `malloc`, `memcpy`; intended for hosts lacking `strndup`. Returns `NULL` on allocation failure.
