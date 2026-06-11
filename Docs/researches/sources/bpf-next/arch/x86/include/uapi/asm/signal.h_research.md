# Research: sources/bpf-next/arch/x86/include/uapi/asm/signal.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/signal.h`
Purpose: x86 signal-number and signal-structure UAPI. Important symbols: signal constants, `SIGRTMIN/MAX`, `SA_RESTORER`, `MINSIGSTKSZ`, `SIGSTKSZ`, `struct sigaction`, `stack_t`. Dependencies/integration: shared with libc and user programs; includes generic signal-def extensions. Risks/study notes: i386 and x86-64 `struct sigaction` layouts differ; this is core userspace ABI.
