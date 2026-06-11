# Research: sources/bpf-next/arch/x86/include/uapi/asm/msgbuf.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/msgbuf.h`
Purpose: x32-specific SysV message-queue structure override; generic headers are used for other ABIs. Important symbols: `struct msqid64_ds` under `__x86_64__ && __ILP32__`. Dependencies/integration: preserves x32 binary layout compatibility with x86_64 kernel expectations. Risks/study notes: conditional structure selection is the whole point; code handling x32 must not assume generic 32-bit layout.
