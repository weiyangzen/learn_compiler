# Research: sources/bpf-next/arch/mips/bcm47xx/Makefile

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/Makefile`
Purpose: object list for BCM47xx arch support. Important config role: always builds IRQ/PROM/serial/setup/time plus board/buttons/leds/workarounds into the arch object. Integration: defines the compilation surface for the BCM47xx machine family. Study note: no conditional object gating here; most feature splits happen inside source via `CONFIG_BCM47XX_SSB/BCMA`.
