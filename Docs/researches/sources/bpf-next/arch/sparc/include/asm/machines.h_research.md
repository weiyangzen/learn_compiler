# Research: sources/bpf-next/arch/sparc/include/asm/machines.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/machines.h`
- Purpose: decodes `idprom` machine type fields into architecture and machine subtypes.
- Key symbols/config: `struct Sun_Machine_Models`, `SM_ARCH_MASK`, `SM_TYP_MASK`, and named machine constants for LEON and classic sun4m models.
- Dependencies/integration: platform-identification logic combines this with `idprom.h`.
- Risks/study notes: comments explicitly say some values are ambiguous for `SM_SUN4M_OBP` and require OpenBoot consultation; the table is not sufficient on its own.
