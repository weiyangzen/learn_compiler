# Research: sources/bpf-next/drivers/pcmcia/ricoh.h

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/ricoh.h`
Header for Ricoh/CardBus bridge quirks used only from `yenta_socket.c` when `__YENTA_H` is defined. It contains register definitions plus inline override helpers for zoom video, CLKRUN control, save/restore, and `ricoh_override()`. Dependencies are Yenta helpers (`config_read*`, `config_write*`), PCI IDs, and the global `disable_clkrun` module parameter. Study note: this is not a standalone driver; it is a vendor-specific policy patch layer over Yenta initialization.
