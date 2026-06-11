# Research: sources/bpf-next/arch/x86/include/uapi/asm/unistd.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/unistd.h`
Purpose: x86 syscall-number dispatcher header with x32 syscall-bit definition and ABI-specific includes. Important symbols: `__X32_SYSCALL_BIT`. Dependencies/integration: userspace syscall macros and generated `unistd_{32,64,x32}.h` headers from Kbuild. Risks/study notes: x32 tagging is semantic, and user code sometimes expects `int`-typed macros.
