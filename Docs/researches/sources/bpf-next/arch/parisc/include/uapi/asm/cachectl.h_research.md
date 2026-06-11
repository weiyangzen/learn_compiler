# Research: sources/bpf-next/arch/parisc/include/uapi/asm/cachectl.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/cachectl.h`
Purpose: UAPI flags for `cacheflush` syscall.

Important symbols/configuration:
- `ICACHE`, `DCACHE`, `BCACHE`.

Dependencies/integration:
- Used by `SYSCALL_DEFINE3(cacheflush, ...)` in `cache.c`.

Risks/study notes:
- Flag ABI must match syscall implementation.
