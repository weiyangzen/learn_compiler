# Research: sources/bpf-next/arch/mips/include/asm/compat.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/compat.h`
Purpose: MIPS 32-bit compatibility ABI types, structs, and helpers. Key symbols: compat uid/gid/stat/statfs/ipc structs, `compat_stack_t`, `is_compat_task()`, `_COMPAT_NSIG`, `COMPAT_UTS_MACHINE`. Dependencies/integration: used by compat syscalls, signal code, IPC, and stat translation. Risks/study: MIPS has a nonstandard `compat_sigaltstack` field order, called out explicitly.
