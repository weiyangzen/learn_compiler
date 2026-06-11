# Research: sources/bpf-next/arch/arm64/include/uapi/asm/fcntl.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/fcntl.h`
Purpose: arm64 open/fcntl flag definitions with AArch32-compatible values.

Important symbols/configuration: overrides `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`, then includes `asm-generic/fcntl.h`.

Dependencies/integration: UAPI for libc/syscall callers.

Risks/study notes: comment notes compat motivation; values are ABI and must stay stable.
