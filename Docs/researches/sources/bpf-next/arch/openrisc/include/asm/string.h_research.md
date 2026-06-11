# Research: sources/bpf-next/arch/openrisc/include/asm/string.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/string.h`
- Purpose: advertises arch-provided `memset`/`memcpy`.
- Important symbols: `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCPY`, extern prototypes.
- Dependencies/integration: implementations live in `arch/openrisc/lib`.
- Risks/study notes: kernel will prefer these over generic routines, so correctness/perf issues propagate widely.
