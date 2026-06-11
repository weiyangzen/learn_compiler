# Research: sources/bpf-next/arch/arm/include/asm/ptrace.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/ptrace.h`
Purpose: ARM saved-register format and many execution-state predicates/helpers. Key symbols/config: `struct pt_regs`, `svc_pt_regs`, `user_mode`, `thumb_mode`, `isa_mode`, `valid_user_regs()`, `regs_get_register()`, `current_pt_regs()`, `it_advance()`, syscall trace hooks, and frame-pointer selection depending on Thumb-2. Dependencies/integration: core ABI surface for traps, signals, ptrace, syscall entry, and stack unwinding. Risks/study notes: CPSR sanitization in `valid_user_regs()` is security-sensitive; IT-state advancement logic is subtle and Thumb-specific.
