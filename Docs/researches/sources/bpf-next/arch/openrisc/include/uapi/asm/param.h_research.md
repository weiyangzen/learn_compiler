# Research: sources/bpf-next/arch/openrisc/include/uapi/asm/param.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/uapi/asm/param.h`
- Purpose: userspace-visible exec page size plus generic params.
- Important symbols: `EXEC_PAGESIZE 8192`.
- Dependencies/integration: matches OpenRISC 8 KiB page assumption elsewhere.
- Risks/study notes: ABI-visible page size matters for loaders and mmap behavior expectations.
