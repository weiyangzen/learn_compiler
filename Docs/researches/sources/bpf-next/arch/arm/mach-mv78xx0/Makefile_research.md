# Research: sources/bpf-next/arch/arm/mach-mv78xx0/Makefile

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mv78xx0/Makefile`
- Builds core SoC support (`common.o`, `mpp.o`, `irq.o`, `pcie.o`) and conditionally the Buffalo board file.
- Integration role: this mach directory relies heavily on shared `plat-orion` code, reflected by the include path override.
