# Research: sources/bpf-next/arch/xtensa/include/asm/ptrace.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/ptrace.h`
Purpose: kernel-facing saved-register layout. Key symbols: `struct pt_regs`, `task_pt_regs`, `user_mode`, `return_pointer`, syscall trace hooks. Dependencies: coprocessor/core optional state and stack layout constants. Integration role: exception entry/exit, syscall tracing, stack walking, ptrace, and signal delivery all consume this exact frame shape. Risks/study notes: comments note kernel exception frames only save 16 regs; consumers must respect that partial-save model.
