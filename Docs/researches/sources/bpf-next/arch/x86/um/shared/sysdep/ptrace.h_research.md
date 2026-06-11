# Research: sources/bpf-next/arch/x86/um/shared/sysdep/ptrace.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/ptrace.h`
Purpose: defines the host-register-array layout abstraction backing UML register access. Important symbols: `MAX_REG_OFFSET/NR`, `REGS_*`, `UPT_*`, `struct uml_pt_regs`, `host_fp_size`, `arch_init_registers()`. Dependencies: generated `user_constants.h`, bitness-specific ptrace headers. Integration role: core shared representation used across signal, ptrace, syscall, and stub code. Risks/study notes: `uml_pt_regs` carries variably sized FP state tail storage, so allocation sizing elsewhere is important.
