# Research: sources/bpf-next/arch/mips/include/asm/string.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/string.h`
- Arch capability declaration header advertising MIPS-provided `memset`, `memcpy`, and `memmove`.
- The `__HAVE_ARCH_*` macros steer generic kernel headers to prefer these implementations.
- Study note: this file is only an interface surface; performance/correctness live in external arch string routines.
