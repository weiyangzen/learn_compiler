# Research: sources/bpf-next/arch/powerpc/platforms/44x/Makefile

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/Makefile`
Purpose: build manifest for 44x platform objects, with conditional inclusion by Kconfig symbols.
Key symbols/config: always-built core objects (`misc_44x.o`, `machine_check.o`, `uic.o`, `soc.o`), conditional board/platform objects (`ppc44x_simple.o`, `canyonlands.o`, `fsp2.o`, `pci.o`, `gpio.o`, `cpm.o`, `hsta_msi.o`).
Dependencies/integration: mirrors Kconfig feature splits and selects platform support code into the architecture build.
Risks/study notes: object inclusion order is mostly conventional, but `idle.o` is suppressed when `CONFIG_PPC4xx_CPM=y`, indicating CPM replaces the generic 44x idle path.
