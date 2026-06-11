# Research: sources/bpf-next/arch/riscv/kernel/vdso/rt_sigreturn.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/rt_sigreturn.S`
VDSO trampoline for `rt_sigreturn`. It loads `__NR_rt_sigreturn` into `a7` and performs `ecall`, with signal-frame CFI annotations.

Integration role is essential for native signal return under MMU builds. Risk is ABI-sensitive but minimal in implementation.
