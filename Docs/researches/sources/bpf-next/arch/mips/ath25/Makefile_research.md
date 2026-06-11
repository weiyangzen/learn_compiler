# Research: sources/bpf-next/arch/mips/ath25/Makefile

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath25/Makefile`
Purpose: Kbuild manifest for ATH25 machine support.

Important symbols/configuration: always builds `board.o prom.o devices.o`; optional `early_printk.o`; SoC-specific `ar5312.o` and `ar2315.o` compiled under corresponding configs.

Dependencies: Kbuild only.

Integration role: organizes common vs per-SoC ATH25 implementation units.

Risks: none beyond normal object selection.

Study notes: confirms split between shared logic (`board.c`, `devices.c`) and SoC backends.
