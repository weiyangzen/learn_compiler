# Research: sources/bpf-next/arch/alpha/include/asm/ptrace.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/ptrace.h`
Purpose: Alpha ptrace/register helpers. Key symbols: `arch_has_single_step()`, `user_mode()`, `instruction_pointer()`, `task_pt_regs()`, `current_pt_regs()`, `force_successful_syscall_return()`. Depends on `uapi/asm/ptrace.h` and `PAGE_SIZE`/thread-stack layout. Role: translates between generic tracing code and Alpha register/frame conventions. Risks/study: `pt_regs` lives at the end of the 2-page thread stack.
