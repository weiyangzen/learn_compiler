# Research: sources/bpf-next/arch/arm64/include/asm/syscall_wrapper.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/syscall_wrapper.h`
Purpose: arm64 `SYSCALL_DEFINE*`/compat wrapper expansion. It maps `pt_regs` register slots to typed arguments, creates the arch entrypoints `__arm64_sys_*` / `__arm64_compat_sys_*`, and preserves metadata/error-injection/protection hooks from generic syscall machinery. Integration: this is the macro bridge from high-level syscall definitions to the arm64 calling convention.
