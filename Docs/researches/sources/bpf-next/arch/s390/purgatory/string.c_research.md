# Research: sources/bpf-next/arch/s390/purgatory/string.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/purgatory/string.c`
Thin wrapper that reuses the generic string implementation with `__HAVE_ARCH_MEMCMP` defined. Integration role is to provide freestanding string routines inside purgatory with minimal duplicated code. Risk is only whatever symbols the included generic file expects under this constrained build.
