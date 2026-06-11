# Research: sources/bpf-next/include/linux/string.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/string.h`
Purpose: central kernel string/memory API header, mixing declarations, safe wrappers, user-copy helpers, and compile-time-checked replacement macros. Important symbols/config: `memdup_array_user()`, `vmemdup_array_user()`, `strscpy`/`strscpy_pad`, `memzero_explicit()`, `strtomem*`, `memtostr*`, `memset_after`, `memset_startat`, `str_has_prefix`, plus `CONFIG_BINARY_PRINTF` and `CONFIG_FORTIFY_SOURCE` hooks. Dependencies/integration: pulls from `asm/string.h`, overflow checking, object-size/compiler helpers, alloc hooks, and fortify instrumentation. Risks/study notes: many macros require compile-time-known object sizes and correct `__nonstring`/C-string annotations; overlapping copies remain undefined in several helpers; free API differs by allocator (`kfree`, `kvfree`), and `strscpy()` truncation reports `-E2BIG`.
