# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/tulip.h

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/tulip.h`
- Purpose: central ABI/header for the Tulip-family driver set. It defines chip IDs, CSR offsets, descriptor layouts, media flags, private state, and small RX/TX control helpers.
- Important symbols: `struct tulip_private`, `struct tulip_chip_table`, `struct mediatable`, `enum chips`, CSR enums, descriptor status bits, `tulip_start_rxtx()`, `tulip_stop_rxtx()`, `tulip_restart_rxtx()`, `tulip_tx_timeout_complete()`.
- Dependencies/integration: included by all Tulip subfiles and also by `winbond-840.c` for shared constants like `RX_RING_SIZE`, `TX_RING_SIZE`, `DescOwned`, and `TULIP_BAR`.
- Risks: this header is effectively a hardware contract. Many fields are chip-family overloaded (`nway`, `mediasense`, `advertising[]`, `phys[]`), and bitfield-heavy state can be easy to misuse. Inline helpers rely on precise CSR semantics and timing.
- Study notes: `tulip_private` is the key map of the driver. `tulip_chip_table` explains how per-chip timers/tasks/link handling are plugged into the common core.
