# Research: sources/bpf-next/arch/openrisc/lib/Makefile

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/lib/Makefile`
- Purpose: builds arch-specific utility routines.
- Important symbols: `delay.o string.o memset.o memcpy.o`.
- Dependencies/integration: feeds exported symbols and overrides declared in asm headers.
- Risks/study notes: both assembly and C implementations coexist; object order can matter for symbol resolution only if duplicates exist elsewhere.
