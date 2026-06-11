# Research: sources/bpf-next/arch/sparc/include/asm/parport.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/parport.h`
- Purpose: parport wrapper selecting sparc64-specific support or the generic implementation.
- Key symbols/config: sparc64 gets `parport_64.h`; others fall back to `asm-generic/parport.h`.
- Dependencies/integration: parport subsystem include point.
- Risks/study notes: only sparc64 carries custom DMA/platform glue here.
