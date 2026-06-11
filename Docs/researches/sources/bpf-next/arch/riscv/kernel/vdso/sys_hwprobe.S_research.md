# Research: sources/bpf-next/arch/riscv/kernel/vdso/sys_hwprobe.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/sys_hwprobe.S`
Raw syscall wrapper symbol `riscv_hwprobe` used by the VDSO C implementation as a fallback path. It issues `ecall` with `__NR_riscv_hwprobe`.

Integration role is the escape hatch when cached VDSO answers are insufficient.
