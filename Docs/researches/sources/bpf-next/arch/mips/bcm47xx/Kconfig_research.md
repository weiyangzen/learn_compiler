# Research: sources/bpf-next/arch/mips/bcm47xx/Kconfig

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/Kconfig`
Purpose: build-time selection between legacy SSB-based and newer BCMA-based BCM47xx support. Important config: `BCM47XX_SSB` vs `BCM47XX_BCMA`, each selecting different CPU ISA/features and bus drivers. Integration: determines major runtime code paths in `setup.c`, `irq.c`, `serial.c`. Risks/study notes: both default `y`, so combined images may support both families; selected CPU features materially affect generated kernel ABI/ISA.
