# Research: sources/bpf-next/arch/loongarch/include/asm/syscall.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/syscall.h`
- Purpose/keys: LoongArch syscall ABI helpers: number in `regs[11]`, return/error in `regs[4]`, rollback via `orig_a0`, argument extraction for six-arg syscalls, and audit arch ID.
- Deps/role: used by ptrace/seccomp/audit/syscall tracing layers and VDSO fallback logic.
- Risks/notes: argument handling relies on the LoongArch calling convention split between `orig_a0` and `regs[5..9]`; wrong register mapping would break tracing and seccomp.
