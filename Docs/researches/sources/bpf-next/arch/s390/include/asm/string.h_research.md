# Research: sources/bpf-next/arch/s390/include/asm/string.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/string.h`
s390 string/memory primitive declarations and inline asm implementations for selected operations when sanitizers/fortify permit. It conditionally exposes optimized `memchr`, `memscan`, `strcat`, `strlen`, `strnlen`, and typed memset helpers, so the main study axis is how KASAN/KMSAN/FORTIFY change which symbols are inline vs external.
