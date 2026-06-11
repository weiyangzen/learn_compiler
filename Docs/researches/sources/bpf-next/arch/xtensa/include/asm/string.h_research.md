# Research: sources/bpf-next/arch/xtensa/include/asm/string.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/string.h`
Purpose: arch string/mem primitives. Key symbols: inline asm `strcpy`/`strncpy`/`strcmp`/`strncmp`; external `mem*`; KASAN non-instrumented overrides. Integration role: low-level libc-like routines, including sanitizer-sensitive paths. Risks/study notes: KASAN/FORTIFY interaction is explicit; inline asm semantics and endianness/register usage matter.
