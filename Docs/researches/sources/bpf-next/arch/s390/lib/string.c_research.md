# Research: sources/bpf-next/arch/s390/lib/string.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/string.c`
- Purpose: optimized string/memory search/compare routines using s390 string instructions.
- Important symbols: helper scanners `__strend()`/`__strnend()`, and exported implementations of `strlen`, `strnlen`, `strcat`, `strlcat`, `strncat`, `strcmp`, `strstr`, `memchr`, `memcmp`, and `memscan` when the corresponding `__HAVE_ARCH_*` macros are enabled.
- Dependencies: inline assembly using `srst`, `mvst`, `clst`, `clcle`, plus generic string headers and export plumbing.
- Integration role: architecture overrides for common libc-style routines.
- Risks: availability is compile-time gated by `__HAVE_ARCH_*`; behavior depends on low-level string instructions and condition-code handling. `clcle()` wraps a somewhat uncommon compare primitive via register-pair setup.
- Study notes: `strstr()` is a simple scan using `clcle()` for fixed-length substring comparison; it is straightforward rather than algorithmically fancy.
