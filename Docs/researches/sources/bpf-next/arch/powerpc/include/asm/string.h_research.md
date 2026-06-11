# Research: sources/bpf-next/arch/powerpc/include/asm/string.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/string.h`
- Declares PowerPC arch-optimized string/memory routines and KASAN-specific intrinsic routing.
- Important pieces are `__HAVE_ARCH_*` capability macros, prototypes for `str*`/`mem*`, `memcpy_flushcache()`, KASAN redirection through `__memset`/`__memcpy`/`__memmove`, and PPC64-specific `memset16/32/64` wrappers.
- Integration role is arch override of generic libc-style helpers used all over the kernel, including special handling for instrumentation and flushcache copies.
- Risks/study notes: KASAN changes symbol routing substantially, including macro replacement in non-instrumented files; PPC64 has byte-count-based backends wrapped as element-count APIs, so unit interpretation matters.
