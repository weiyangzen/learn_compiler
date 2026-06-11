# Research: sources/bpf-next/arch/hexagon/include/asm/syscall.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/syscall.h`
Purpose: syscall register ABI helpers. Key items: syscall number is in `regs->r06`; argument getters/setters memcpy six words from `r00..r05`; return/error helpers interpret `r00`; `syscall_fn` is a six-argument function-pointer type; `sys_call_table` is extern. Dependencies/integration: used by ptrace, tracing, seccomp/audit, and trap handling. Risks/study: register numbering is hard-wired; helpers assume a contiguous `pt_regs` register layout.
