# Research: sources/bpf-next/arch/um/include/asm/cpufeature.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/cpufeature.h`
- Purpose: UML/x86 CPU feature API and static feature patching helpers.
- Important symbols: `cpu_has*`, `static_cpu_has()`, feature-flag arrays, and the inline asm in `_static_cpu_has()`.
- Dependencies/integration: mirrors x86 feature infrastructure while targeting UML’s `boot_cpu_data`.
- Risks/study notes: dense alternative-instruction assembly is copied x86-style; correctness depends on matching altinstruction section handling in the UML linker script.
