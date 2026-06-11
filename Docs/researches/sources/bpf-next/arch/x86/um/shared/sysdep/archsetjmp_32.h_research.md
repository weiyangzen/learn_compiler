# Research: sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp_32.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp_32.h`
Purpose: defines 32-bit `jmp_buf` field layout and `JB_IP/JB_SP` names. Integration role: matches assembly in `setjmp_32.S` and `get_thread_reg()`. Risks/study notes: layout is ABI for any code peeking directly into saved contexts.
