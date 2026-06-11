# Research: sources/bpf-next/arch/s390/include/asm/ptrace.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/ptrace.h`
Defines s390 pt_regs and ptrace-visible execution state. It includes pt_regs flag bits (`PIF_*`), PSW32/64 masks, `struct pt_regs`, PER register/event structures, helpers for setting/testing pt_regs flags, user/kernel mode checks, IP/stack/register accessors, kernel-stack argument extraction, and register-name/offset query APIs. Integration is with syscall tracing, ftrace full-regs tagging, KVM guest-fault marking, PER debugging, and generic ptrace; risk is that `pt_regs` is both ABI and internal interrupt frame, so field changes are extremely constrained.
