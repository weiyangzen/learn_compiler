# Research: sources/bpf-next/drivers/comedi/drivers/ni_tiocmd.c

Source group: `group-001211-7228363baf41`
Grouped report: `Docs/researches/groups/group-001211-7228363baf41_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_tiocmd.c`
Purpose: asynchronous command/DMA support split from `ni_tio.c` to avoid a hard dependency there on MITE DMA. Important symbols: `ni_tio_configure_dma`, `ni_tio_input_cmd`, `ni_tio_cmd_setup`, `ni_tio_cmd/cmdtest/cancel`, interrupt acknowledgment helpers, and `ni_tio_handle_interrupt`; dependencies are `mite.h`, `ni_routes.h`, the internal GPCT API, and Comedi async command semantics.

Integration role: this is the command-mode companion for NI counter subdevices, preparing MITE DMA, validating trigger/routing arguments, arming counters, and translating hardware interrupt/error conditions into Comedi async events. Risks/study notes: output commands are explicitly unsupported, interrupt-driven non-DMA commands are unsupported, some start-trigger validation is deferred/commented out, and e-series gate IRQ ack behavior differs from m-series/660x because DMA can auto-ack certain conditions.
