# Research: sources/bpf-next/drivers/pcmcia/soc_common.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/soc_common.c`
Common SoC PCMCIA substrate shared by SA11xx/PXA and similar integrated controllers: manages clocks, GPIO/IRQ setup, regulator handling, polling+IRQ event detection, socket state translation, sysfs status, and generic `pccard_operations`. Important symbols are `soc_pcmcia_regulator_set`, `soc_common_pcmcia_get_timing`, `soc_common_pcmcia_skt_state`, `soc_common_pcmcia_config_skt`, `soc_pcmcia_add_one`, `soc_pcmcia_remove_one`, and the `soc_common_pcmcia_operations` table. It depends on `soc_common.h`, `pccard_static_ops`, cpufreq notifiers, GPIO/regulator APIs, and socket low-level ops supplied by board/core drivers. Risks/study notes: the code intentionally polls even when IRQs exist, directly changes IRQ trigger type on `socket.pci_irq` despite uncertain ownership, and mixes legacy GPIO integers with descriptor-based flows.
