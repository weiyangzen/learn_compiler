# Research: sources/bpf-next/arch/arm64/kernel/sigreturn32.S

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/sigreturn32.S`
Purpose: embedded AArch32/Thumb sigreturn trampolines placed in read-only data for compat signal handlers lacking `SA_RESTORER`. Important symbols: `__aarch32_sigret_code_start/end` and the literal instruction bytes for `sigreturn` and `rt_sigreturn`. Dependencies: compat syscall numbers from `unistd_compat_32.h`. Integration: referenced indirectly from compat signal setup to provide fixed user-visible return stubs. Study note: comments describe ARM vs Thumb encodings, but the artifact here is raw byte sequences rather than assembler mnemonics, so endianness/ordering should be read carefully.
