# Research: sources/bpf-next/arch/riscv/kernel/syscall_table.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/syscall_table.c`
Builds the RISC-V syscall dispatch table. It first declares all `__riscv_<call>` entry points using `asm/syscall_table.h`, then initializes `sys_call_table[]` with `__riscv_sys_ni_syscall` defaults and per-number overrides from the same header.

Integration role is pure syscall ABI plumbing. Risk is low, but correctness depends on the generated `asm/syscall_table.h` contents matching the arch syscall wrappers.
