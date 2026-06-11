# Research: sources/bpf-next/arch/arm64/include/uapi/asm/auxvec.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/auxvec.h`
Purpose: arm64 ELF auxiliary vector constants.

Important symbols/configuration: defines `AT_SYSINFO_EHDR`, `AT_MINSIGSTKSZ`, `AT_VECTOR_SIZE_ARCH`.

Dependencies/integration: consumed by libc, loader, and signal-stack sizing logic.

Risks/study notes: these are UAPI ABI numbers; changing them is not viable.
