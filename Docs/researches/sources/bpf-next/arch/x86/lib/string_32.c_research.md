# Research: sources/bpf-next/arch/x86/lib/string_32.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/string_32.c`
- Purpose: 32-bit arch overrides for classic string/memory primitives using inline assembly.
- Important symbols: Conditional definitions for `strcpy`, `strncpy`, `strcat`, `strncat`, `strcmp`, `strncmp`, `strchr`, `strlen`, `memchr`, `memscan`, `strnlen`, each guarded by `__HAVE_ARCH_*`.
- Dependencies/integration: Uses x86 string instructions (`lodsb`, `stosb`, `scasb`, `rep*`) and is exported as the architecture implementation when configured.
- Risks/study notes: These routines prioritize hand-tuned register/string-instruction paths over readability. Semantics like `strcmp` returning only sign-like values and `strncat` always forcing a terminator should be read from the asm, not assumed from libc internals.
