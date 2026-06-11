# Research: sources/bpf-next/drivers/net/dsa/realtek/Makefile

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/Makefile`
Purpose: object composition for Realtek DSA drivers.

- Important symbols: `realtek_dsa.o`, `rtl8366.o`, `rtl8365mb.o`, conditional addition of `realtek-mdio.o`, `realtek-smi.o`, `rtl8366rb-leds.o`.
- Integration role: `realtek_dsa.o` is the common framework object (`rtl83xx.o`) plus selected transport backends; chip drivers build separately.
- Dependencies: mirrors the Kconfig transport/subdriver layering.
- Risks: none in code; structurally it shows that interface and chip support are decoupled.
- Study notes: read transport files together with the common `rtl83xx`/chip files, not in isolation.
