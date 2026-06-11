# Research: sources/bpf-next/drivers/net/can/peak_canfd/Makefile

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/peak_canfd/Makefile`
Purpose: build composition for the PEAK PCIe FD driver. `peak_pciefd.o` is assembled from transport-specific `peak_pciefd_main.o` plus shared uCAN logic in `peak_canfd.o`. Integration role: shows the same common-core plus transport split seen in other CAN drivers. Study note: the shared file is transport-agnostic around the firmware message protocol.
