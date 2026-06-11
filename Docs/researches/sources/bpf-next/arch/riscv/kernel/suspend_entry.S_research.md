# Research: sources/bpf-next/arch/riscv/kernel/suspend_entry.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/suspend_entry.S`
Assembly half of CPU suspend/resume. `__cpu_suspend_enter` stores most GPRs plus EPC/STATUS/TVAL/CAUSE into a `suspend_context`, intentionally excluding caller-saved temporaries and `a0`. It returns `1` to C so the finisher path runs.

`__cpu_resume_enter` reloads `gp`, optionally reenables the MMU via `relocate_enable_mmu`, repoints `a0` at the saved context, invokes macros `suspend_restore_csrs` and `suspend_restore_regs`, then returns `0`. Integration role is exact architectural context preservation across low-power transitions. Risk is strict dependence on matching offsets/macros from `asm-offsets.h` and `assembler.h`.
