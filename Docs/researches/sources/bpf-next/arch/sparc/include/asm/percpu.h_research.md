# Research: sources/bpf-next/arch/sparc/include/asm/percpu.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/percpu.h`
Purpose: thin dispatcher selecting `percpu_64.h` or `percpu_32.h` from common include sites. Dependency is entirely on compile-time `__sparc__`/`__arch64__`; integration role is ABI-stable arch include naming. Risk/study note: any build environment that misdefines those macros will silently select the wrong percpu model.
