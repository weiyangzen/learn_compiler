# Research: sources/bpf-next/drivers/net/ethernet/microsoft/mana/Makefile

Source group: `group-002597-328aa1e361e3`
Grouped report: `Docs/researches/groups/group-002597-328aa1e361e3_research.md`

## `sources/bpf-next/drivers/net/ethernet/microsoft/mana/Makefile`

- Purpose: declares the object composition of the `mana` driver module.
- Important symbols/configuration: `mana-objs := gdma_main.o shm_channel.o hw_channel.o mana_en.o mana_ethtool.o mana_bpf.o`.
- Dependencies: `CONFIG_MICROSOFT_MANA` and the listed source files.
- Integration role: makes `mana.o` a composite module and shows major functional slices: GDMA core, shared-memory channel, HWC channel, netdev path, ethtool, BPF/XDP.
- Risks: build ordering is implicit in linker composition; missing source in this work item means integration understanding is partial.
- Study notes: use this file to place `gdma_main.c`, `hw_channel.c`, and `mana_bpf.c` in the full driver architecture.
