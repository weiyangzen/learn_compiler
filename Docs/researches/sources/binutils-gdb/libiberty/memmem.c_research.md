# Research: sources/binutils-gdb/libiberty/memmem.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/memmem.c`
- Purpose: fallback substring search over raw memory.
- Important symbols/configuration: handles empty needle specially, bounds checks `haystack_len < needle_len`, then does naive first-byte check plus `memcmp`.
- Dependencies/integration: depends on `memcmp`/`string.h`; guarded for non-libc builds.
- Risks/study notes: algorithm is O(n*m) and not optimized for large inputs. It returns `haystack` for empty needle, matching GNU semantics.
