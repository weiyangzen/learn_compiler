# Research: sources/bpf-next/arch/x86/um/signal.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/signal.c`
Purpose: implements UML signal frame setup and `sigreturn`/`rt_sigreturn` restore logic for x86_32 and x86_64, including FP/XSTATE marshalling. Important symbols: `copy_sc_from_user()`, `copy_sc_to_user()`, `setup_signal_stack_sc()`, `setup_signal_stack_si()`, `SYSCALL_DEFINE0(sigreturn)`, `SYSCALL_DEFINE0(rt_sigreturn)`. Dependencies: `host_fp_size`, regset copy helpers, sigframe/ucontext types, `faultinfo`, per-bitness ABI rules. Integration role: core user-signal delivery/return path for UML tasks. Risks/study notes: signal-frame ABI is extremely brittle; 32-bit keeps historical restorer opcodes for GDB signature matching even though the kernel does not use them functionally.
