# Research: sources/bpf-next/arch/x86/include/uapi/asm/sembuf.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/sembuf.h`
Purpose: x86 SysV semaphore ABI structure with arch-specific padding rules. Important symbols: `struct semid64_ds`. Dependencies/integration: used by semaphore syscalls/IPC tooling; distinguishes i386 from x86_64/x32 padding semantics. Risks/study notes: comments note historical x86_64/x32 incompatibility with generic padding, so structure layout is intentionally odd.
