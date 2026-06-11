# Research: sources/bpf-next/drivers/spi/spi-dln2.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-dln2.c`
- Purpose: host driver for the Diolan DLN-2 USB/MFD SPI adapter, translating SPI operations into DLN2 firmware commands.
- Important symbols/configuration: `struct dln2_spi` caches port, speed, bpw, mode, CS, and owns a reusable command buffer; many `DLN2_SPI_*` command constants map the firmware protocol; `dln2_spi_transfer_setup()` lazily reconfigures speed/mode/bpw by disabling the module first; `dln2_spi_rdwr()` segments transfers into chunks of `DLN2_SPI_MAX_XFER_SIZE` while preserving CS via `DLN2_SPI_ATTR_LEAVE_SS_LOW`.
- Dependencies: DLN2 MFD transport helpers (`dln2_transfer*`), platform data with DLN2 port number, runtime PM, SPI core.
- Integration role: controller front-end over another subsystem’s command mailbox, not direct hardware MMIO.
- Risks: every reconfiguration requires module disable/enable, so transfer latency may be high; endian-conversion helpers are correctness-critical for BE; runtime/suspend resets cached state and assumes re-setup on next transfer.
- Study notes: understand the protocol layers in order: module enable, CS enable/select, bus parameter setup, then segmented read/write/read-write commands. This file is protocol-heavy rather than timing/IRQ-heavy.
