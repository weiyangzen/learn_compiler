# Research: sources/bpf-next/arch/x86/include/uapi/asm/bitsperlong.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/bitsperlong.h`
Purpose: selects `__BITS_PER_LONG` for x86, including x32 exception handling. Important symbols: `__BITS_PER_LONG`. Dependencies/integration: exported to userspace headers and generic type machinery via `asm-generic/bitsperlong.h`. Risks/study notes: x32 is intentionally 32-bit long on x86-64; code must not equate `__x86_64__` with 64-bit `long`.
