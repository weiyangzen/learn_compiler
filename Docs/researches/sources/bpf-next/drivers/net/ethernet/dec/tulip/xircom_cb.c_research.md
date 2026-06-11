# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/xircom_cb.c

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/xircom_cb.c`
- Purpose: CardBus Ethernet driver for a Tulip-like Xircom device, using tiny fixed descriptor rings and large coherent pages for RX/TX descriptors plus payload storage.
- Important symbols: `struct xircom_private`, `xircom_probe()`, `xircom_open()`, `xircom_close()`, `xircom_interrupt()`, `xircom_start_xmit()`, `setup_descriptors()`, `transceiver_voodoo()`, `investigate_read_descriptor()`, `investigate_write_descriptor()`.
- Dependencies/integration: standalone PCI/net driver with its own CSR definitions, DMA pages, and interrupt logic. It does not plug into Tulip core, though the CSR layout is Tulip-like.
- Risks: only `NUMDESCRIPTORS == 4`, no NAPI, heavy memcpy-based RX/TX handling, and several FIXME/TODO comments indicate known rough edges. There is also a visible code risk in `deactivate_transmitter()`, which clears bit `~2` even though the transmitter enable path uses bit 13; that mismatch is suspicious.
- Study notes: this driver is small enough to understand end-to-end. Focus on descriptor memory layout (`bufferoffsets[]`) and how link/status interrupts are mixed with opportunistic TX/RX descriptor scavenging.
