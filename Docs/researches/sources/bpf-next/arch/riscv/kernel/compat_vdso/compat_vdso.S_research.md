# Research: sources/bpf-next/arch/riscv/kernel/compat_vdso/compat_vdso.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/compat_vdso.S`
- Purpose: compat wrapper selecting names/path for the 32-bit VDSO image while reusing common VDSO assembly.
- Important symbols: `vdso_start`, `vdso_end`, `__VDSO_PATH`.
- Dependencies: includes `../vdso/vdso.S`.
- Integration role: binds the generic VDSO embedding logic to the compat-specific `.so` artifact.
- Risks: almost all behavior lives in the included shared file, so local changes mainly affect naming/path resolution.
- Study notes: this is a thin indirection layer, not a standalone implementation.
