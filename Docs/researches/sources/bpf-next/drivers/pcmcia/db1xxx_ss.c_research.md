# Research: sources/bpf-next/drivers/pcmcia/db1xxx_ss.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/db1xxx_ss.c`
Purpose: Alchemy Db/Pb1xxx board socket driver supporting several board variants with different card-detect and power-control wiring. Important symbols: `struct db1x_pcmcia_sock`; board-specific detection helpers (`db1000_card_inserted()`, `db1200_card_inserted()`, `db1300_card_inserted()`); IRQ setup that differs between GPIO-edge and threaded level-style insert/eject paths; `db1x_pcmcia_configure()` drives BCSR power/reset bits; `db1x_pcmcia_get_status()` decodes voltage/reset state from BCSR registers. Dependencies: Alchemy board-control/status registers (`bcsr_*`), platform resources, IRQ APIs, static PCMCIA mapping model, PCMCIA core registration. Integration role: adapts assorted Au1x00 development-board socket hardware into generic socket operations and event delivery. Risks/study notes: heavy board-type branching means behavior differs substantially by platform; power/reset semantics come from external PLD/BCSR bits; `virt_io` arithmetic depends on MIPS `mips_io_port_base`, which is architecture-specific and easy to misread.
