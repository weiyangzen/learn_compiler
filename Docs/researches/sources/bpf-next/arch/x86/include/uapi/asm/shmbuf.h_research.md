# Research: sources/bpf-next/arch/x86/include/uapi/asm/shmbuf.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/shmbuf.h`
Purpose: x32-specific SysV shared-memory ABI structures, otherwise deferring to generic headers. Important symbols: `struct shmid64_ds`, `struct shminfo64`. Dependencies/integration: preserves x32 layout compatibility. Risks/study notes: another mixed-ABI header where only x32 diverges.
