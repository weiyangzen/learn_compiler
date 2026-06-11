# Research: sources/bpf-next/arch/riscv/kernel/compat_vdso/rt_sigreturn.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/rt_sigreturn.S`
- Purpose: compat wrapper reusing common VDSO `rt_sigreturn` trampoline implementation.
- Dependencies: `../vdso/rt_sigreturn.S`.
- Integration role: supplies the userspace return trampoline that `compat_signal.c` installs in `regs->ra`.
- Risks: ABI contract is strict; actual logic lives in shared source.
- Study notes: another include-only file.
