# Research: sources/bpf-next/arch/arm64/include/asm/compat.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/compat.h`
Purpose: 32-bit compat ABI types, structs, and task-state helpers on arm64. Key symbols: `compat_stat`, `compat_statfs`, `COMPAT_UTS_MACHINE`, `is_compat_task()`, `compat_arm_syscall()`. Depends on `CONFIG_COMPAT`, thread flags, and generic compat definitions; integrates with syscall dispatch, signal stacks, and compat ELF/stat handling. Risks/study: structure layout is endian-sensitive and ABI-frozen.
