# Research: sources/bpf-next/arch/arc/include/asm/ptrace.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/ptrace.h`
Kernel-side ptrace/register-state definitions. It defines `ecr_reg`, ISA-specific `struct pt_regs`, `struct callee_regs`, mode/query helpers (`user_mode`, `delay_mode`, syscall state), `current_pt_regs()`, register query/access functions, and syscall trace hooks. Integration role is the arch trap ABI surfaced to ptrace, signals, unwinding, and entry code. Risks: `pt_regs` layout differs significantly by ISA/config, so assembly offsets must stay synchronized.
