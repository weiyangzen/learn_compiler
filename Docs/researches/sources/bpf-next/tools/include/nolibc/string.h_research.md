# Research: sources/bpf-next/tools/include/nolibc/string.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/string.h`
Purpose: libc-style memory/string primitives for nolibc, with arch overrides when available.

Important symbols/configuration: `memcmp`, optional weak `memmove/memcpy/memset`, `memchr`, `strcmp`, `strcpy`, `strlen` macro optimization, `strdup/strndup`, `strlcat/strlcpy`, `str{n}cmp`, `strncpy`, `strrchr`, `strstr`, `tolower`, `toupper`.

Dependencies/integration: uses `arch.h` and `std.h`; `malloc` is forward-declared to support duplication helpers.

Risks/study notes: `strlen` macro rewrites to builtin for constants only under optimization. Some functions are exported weakly because compilers/libgcc may emit calls to them.
