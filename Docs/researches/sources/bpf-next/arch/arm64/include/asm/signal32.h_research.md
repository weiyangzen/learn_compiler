# Research: sources/bpf-next/arch/arm64/include/asm/signal32.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/signal32.h`
Purpose: compat signal-frame ABI definitions and setup hooks. It defines `compat_sigcontext`, `compat_ucontext`, and compat signal-frame wrappers, plus frame-setup prototypes or `-ENOSYS` stubs when compat is off. Integration: 32-bit user ABI surface; risk is strict layout/alignment compatibility.
