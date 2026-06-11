# Research: sources/bpf-next/arch/riscv/kernel/compat_vdso/note.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/note.S`
- Purpose: compat wrapper reusing common ELF note emission for the VDSO.
- Dependencies: `../vdso/note.S`.
- Integration role: contributes note metadata to the compat VDSO image.
- Risks: none local beyond include wiring.
- Study notes: include-only shim.
