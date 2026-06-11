# Research: sources/bpf-next/arch/arc/include/asm/string.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/string.h`
Declares ARC arch overrides for `memset`, `memcpy`, `memcmp`, `strchr`, `strcpy`, `strcmp`, and `strlen`, setting the corresponding `__HAVE_ARCH_*` macros. Integration role is optimized libc-like kernel primitives. Risk is ABI/performance only; implementations are outside this prompt.
