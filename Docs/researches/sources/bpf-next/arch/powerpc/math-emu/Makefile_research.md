# Research: sources/bpf-next/arch/powerpc/math-emu/Makefile

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/Makefile`
Build wiring for PowerPC software FP emulation. `math-emu-common-objs` are shared by “HW unimplemented” and full emulation modes; `CONFIG_SPE` adds `math_efp.o`; `CFLAGS_*` disable builtin `fabs` and selectively relax or re-enable missing-prototype warnings. Integration role is feature-to-object mapping; study notes are the split between trap-on-unimplemented hardware assistance and full software emulation.
