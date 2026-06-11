# Research: sources/bpf-next/drivers/net/ethernet/renesas/sh_eth.h

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/sh_eth.h`
- Purpose: shared ABI/config header for `sh_eth.c`, covering register numbering, bit definitions, descriptor formats, SoC capability descriptors, and driver-private state.
- Important symbols/configuration: register enum values are abstract indices, later mapped to physical offsets by per-SoC arrays; `struct sh_eth_txdesc`/`sh_eth_rxdesc` define DMA ring format; `struct sh_eth_cpu_data` is the variant capability table contract; `struct sh_eth_private` stores runtime ring, PHY, TSU, PM, and feature state.
- Dependencies: used by `sh_eth.c`; depends on kernel types and compile-time config for `SH_ETH_RX_ALIGN`.
- Integration role: enables a single source file to support gigabit, fast Ethernet, TSU, dual-port, and WoL-capable variants by switching on `register_type` plus feature bits.
- Risks: ethtool register dump stability depends on the register enum order not changing except append-only; packed/aligned descriptor structs are hardware-facing ABI and must stay exact; many feature flags are negative (`no_*`) and easy to misuse.
- Study notes: the most important abstractions are `struct sh_eth_cpu_data` and the TX/RX descriptor status bits (`TD_*`, `RD_*`), since the core driver logic branches on them everywhere.
