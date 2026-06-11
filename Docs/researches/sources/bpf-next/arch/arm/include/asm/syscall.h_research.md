# Research: sources/bpf-next/arch/arm/include/asm/syscall.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/syscall.h`
Purpose: ARM syscall number/argument/result accessors for generic tracing/seccomp/audit code. Key symbols/config: `NR_syscalls`, `syscall_get_nr`, OABI detection, rollback/error/return-value setters, syscall-number mutation, argument getters/setters, and arch ID. Dependencies/integration: depends on `thread_info->abi_syscall`, OABI/EABI config, and `pt_regs` layout. Risks/study notes: skipping a syscall by setting nr to `-1` requires explicitly setting return value to `-ENOSYS`; OABI masking rules are a key ABI detail.
