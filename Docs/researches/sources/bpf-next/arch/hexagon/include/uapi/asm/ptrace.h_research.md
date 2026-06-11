# Research: sources/bpf-next/arch/hexagon/include/uapi/asm/ptrace.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/uapi/asm/ptrace.h`
Purpose: UAPI ptrace register-access macros. Key items: `instruction_pointer()`, `user_stack_pointer()`, and `profile_pc()` map into `pt_regs`. Dependencies/integration: shared by ptrace, profiling, and debug tooling. Risks/study: `r29` is the user stack pointer by ABI.
