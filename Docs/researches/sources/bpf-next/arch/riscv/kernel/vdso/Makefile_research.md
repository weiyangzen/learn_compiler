# Research: sources/bpf-next/arch/riscv/kernel/vdso/Makefile

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/Makefile`
Build recipe for the RISC-V VDSO shared object. It defines exported symbols, compiler/linker flags, optional CFI build modifiers, object lists, linker script generation, symbol-offset extraction, and stripping/check rules.

Important knobs are `vdso-syms`, `VDSO_CFI_BUILD`, `CFI_MARCH`, `CFI_FULL`, `vdso_offsets`, and the `vdsold_and_check` rule that only exports `__vdso_*` symbols. Integration role is ABI/tooling-critical build plumbing. Risk is that symbol/export list changes directly affect userspace-visible VDSO ABI.
