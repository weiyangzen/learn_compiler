# Research: sources/bpf-next/drivers/net/ethernet/tundra/Kconfig

Source group: `group-002671-6a699aae842a`
Grouped report: `Docs/researches/groups/group-002671-6a699aae842a_research.md`

## `sources/bpf-next/drivers/net/ethernet/tundra/Kconfig`
- Purpose: build-time entry point for Tundra Ethernet support.
- Important configuration: `NET_VENDOR_TUNDRA` gates the vendor subtree and depends on `TSI108_BRIDGE`; `TSI108_ETH` is the actual tristate for the Tsi108 gigabit driver and builds module `tsi108_eth`.
- Integration role: this is the only visible config hook for the Tundra driver in the prompt.
- Study notes: the vendor menu is default-enabled, but the actual driver still depends on the bridge/platform symbol.
