# Research: sources/bpf-next/arch/x86/include/asm/vdso/getrandom.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vdso/getrandom.h`
Purpose: tiny x86-64 inline fallback for issuing `getrandom()` directly from vDSO code. Important symbols: `getrandom_syscall(void *buffer, size_t len, unsigned int flags)` and the inline `syscall` asm using `__NR_getrandom` with SysV register assignments. Dependencies: `asm/unistd.h`; guarded out for assembler. Integration role: provides a syscall escape hatch for vDSO-side random helpers without depending on libc wrappers. Risks: hardcodes the `syscall` ABI and clobbers `rcx`/`r11`/`memory`; visible implementation is x86-64 specific, so portability is intentionally not provided here.
