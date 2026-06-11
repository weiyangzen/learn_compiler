# Research: sources/bpf-next/arch/arm/include/asm/vfp.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/vfp.h`
Purpose: VFP/FPSCR/FPEXC/MVFR register bit definitions and `vfp_disable()` declaration. Key symbols/config: FPSID/FPEXC/FPSCR/MVFR masks and descriptor packing masks like `VFPOPDESC_*`. Dependencies/integration: used by VFP save/restore, trap, and feature-detection code plus assembly macros. Risks/study notes: pure register ABI definitions, but many fields are exception/feature-critical.
