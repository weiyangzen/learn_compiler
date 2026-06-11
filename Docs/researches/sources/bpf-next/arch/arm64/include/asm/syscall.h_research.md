# Research: sources/bpf-next/arch/arm64/include/asm/syscall.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/syscall.h`
Purpose: pt_regs-based syscall introspection/mutation helpers. It exposes syscall tables, get/set/rollback APIs, compat-aware return/error handling, argument extraction/injection, and audit-arch selection. Risk: `syscall_set_nr(..., -1)` must synthesize `-ENOSYS` immediately or the old `x0` argument would leak as the return value.
