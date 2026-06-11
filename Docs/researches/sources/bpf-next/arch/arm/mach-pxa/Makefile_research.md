# Research: sources/bpf-next/arch/arm/mach-pxa/Makefile

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/Makefile`
Purpose: build graph for mach-pxa objects. Key symbols/config: common objects are always linked first (`devices.o generic.o irq.o reset.o`), then PM objects under `CONFIG_PM`, then SoC-family objects keyed by `CONFIG_PXA25x/27x/3xx`, DT object `pxa-dt.o`, and legacy board files such as `gumstix.o`, `am200epd.o`, `am300epd.o`, `spitz.o`. Dependencies/integration: comment notes board order must match `Kconfig`, which matters for legacy machine registration and initcall expectations. Risks/study notes: this file documents layering: common code precedes board-specific code, which several comments in source rely on.
