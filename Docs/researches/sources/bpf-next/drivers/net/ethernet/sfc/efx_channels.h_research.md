# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx_channels.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_channels.h`
- Purpose: declarations for channel/interrupt/eventq/NAPI management and an inline helper for RX hardware-drop accounting.
- Key symbols: `efx_get_queue_stat_rx_hw_drops()` sums CRC, truncation, overlength, no-desc truncation, and bad-mport counters.
- Dependencies: expects `struct efx_nic` / `struct efx_channel` definitions from `net_driver.h`.
- Integration role: imported by core lifecycle code, ethtool ring resize code, and stats paths.
- Risks: the inline drop counter encodes what the driver considers “HW drops”; readers must not assume it matches firmware counters.
- Study notes: useful as an index into the larger `efx_channels.c` implementation.
