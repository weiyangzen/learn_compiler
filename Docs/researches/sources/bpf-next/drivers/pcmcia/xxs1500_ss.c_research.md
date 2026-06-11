# Research: sources/bpf-next/drivers/pcmcia/xxs1500_ss.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/xxs1500_ss.c`
Standalone PCMCIA socket-services driver for the MyCable XXS1500, using fixed GPIO numbers and fixed physical windows instead of the shared SoC common layer. Important symbols are `struct xxs1500_pcmcia_sock`, GPIO-based status/configure logic, custom static-map `set_io_map` / `set_mem_map`, card-detect IRQ handler, and the platform driver probe/remove. It depends on platform resources named `pcmcia-attr`, `pcmcia-mem`, `pcmcia-io`, `pccard_static_ops`, and MIPS `mips_io_port_base` behavior. Risks/study notes: only 3.3V cards are supported, reset deassert waits 500 ms, and the `ioremap(...) - mips_io_port_base` arithmetic is architecture-specific and fragile to misunderstand.
