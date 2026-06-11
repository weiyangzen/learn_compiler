# Research: sources/bpf-next/arch/mips/vdso/Kconfig

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/vdso/Kconfig`
- Purpose/integration: disables MIPS VDSO when building for microMIPS.
- Key symbols/deps: `MIPS_DISABLE_VDSO` defaults true when `CPU_MICROMIPS`.
- Study notes: rationale is explicit in the comment: GCC can emit GOT-using calls that are unusable in this relocation-free VDSO.
