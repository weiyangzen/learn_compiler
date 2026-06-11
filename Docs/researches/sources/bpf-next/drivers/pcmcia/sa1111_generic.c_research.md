# Research: sources/bpf-next/drivers/pcmcia/sa1111_generic.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/sa1111_generic.c`
Core PCMCIA support for SA1111 companions: reads socket state from controller registers, programs power/reset bits in `PCCR`, allocates socket wrappers, and dispatches to machine-specific add logic. Key symbols are SA1111 register definitions, `sa1111_pcmcia_socket_state`, `sa1111_pcmcia_configure_socket`, `sa1111_pcmcia_add`, and the `sa1111_driver` probe/remove flow. It depends on `soc_common`, `sa11xx_base`, SA1111 clock/IRQ/resource APIs, and board init functions such as Jornada720/Neponset. Risks/study notes: multi-socket add has no rollback on mid-loop failure, so partial registration is possible; power bit assembly sets both-socket bits then masks per socket, which is subtle but deliberate.
