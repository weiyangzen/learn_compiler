# Research: sources/bpf-next/arch/m68k/sun3/Makefile

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/sun3/Makefile`
Purpose: Sun-3 directory build rules. Always-built objects are `sun3ints.o`, `sun3dvma.o`, `idprom.o`; `CONFIG_SUN3` additionally brings `config.o`, `mmu_emu.o`, `leds.o`, `dvma.o`, `intersil.o`, and `prom/`. Risk/study note: the split suggests some helpers are reused by Sun-3x while true Sun-3 MMU/PROM pieces are conditional.
