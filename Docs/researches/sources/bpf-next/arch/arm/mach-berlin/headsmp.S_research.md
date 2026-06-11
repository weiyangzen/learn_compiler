# Research: sources/bpf-next/arch/arm/mach-berlin/headsmp.S

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-berlin/headsmp.S`
- Purpose and role: exports `boot_inst`, the reset-vector instruction secondary CPUs execute after reset.
- Key symbols/config: `boot_inst: ldr pc, [pc, #140]`.
- Dependencies, risks, study notes: `platsmp.c` writes this instruction into the exception vector and populates the software reset address it dereferences. This is a minimal but strict ABI between assembly and C.
