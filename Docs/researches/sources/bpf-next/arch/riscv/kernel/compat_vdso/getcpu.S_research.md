# Research: sources/bpf-next/arch/riscv/kernel/compat_vdso/getcpu.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/getcpu.S`
- Purpose: compat wrapper reusing common VDSO `getcpu` implementation.
- Dependencies: `../vdso/getcpu.S`.
- Integration role: provides compat-userland `getcpu` without a syscall transition.
- Risks: behavior defined entirely in shared source.
- Study notes: include-only shim.
