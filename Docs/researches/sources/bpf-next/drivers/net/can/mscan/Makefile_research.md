# Research: sources/bpf-next/drivers/net/can/mscan/Makefile

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/mscan/Makefile`
Purpose: build wiring for MSCAN. It produces `mscan-mpc5xxx.o` from the generic controller file `mscan.o` plus the platform wrapper `mpc5xxx_can.o`. Integration role: mirrors the generic-core plus glue split, but much simpler than M_CAN. Study note: read `mscan.h` first because the register layout is dense and old-style.
