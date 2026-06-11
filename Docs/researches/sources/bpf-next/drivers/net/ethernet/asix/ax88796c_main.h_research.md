# Research: sources/bpf-next/drivers/net/ethernet/asix/ax88796c_main.h

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_main.h`
- Purpose: central AX88796C driver ABI header with state structs, register map, descriptor formats, and control bits.
- Important symbols: `struct ax88796c_device`, `struct ax88796c_pcpu_stats`, event/flow-control/private-flag bits, `struct tx_pkt_info`, `struct rx_header`, and the full page/register constant set.
- Dependencies: generic netdevice/MII headers and the SPI transport header.
- Integration role: shared contract between `main.c`, `ioctl.c`, and `spi.c`; this file defines the device-visible layout and most of the internal state model.
- Risks/study notes: `IMR_DEFAULT` is defined as `IMR_TXERR` only; TX/RX header bitfields are the hardware wire format, so any mismatch here would corrupt on-the-wire SPI frames; the header makes clear that compression support is modeled as a private flag (`AX_CAP_COMP`).
