# Research: sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe.h

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe.h`
- Purpose: Shared private definitions for the Mucse rnpgbe driver.
- Important symbols/configuration: Board enum (`board_n500`, `board_n210`), mailbox state in `struct mucse_mbx_info`, device state in `struct mucse_hw` and `struct mucse`, device IDs, and `mucse_hw_wr32()` MMIO write helper.
- Dependencies: Linux PCI/netdev/mutex types; used across all rnpgbe source files.
- Integration role: Central driver-private ABI.
- Risks: `struct mucse_stats` currently tracks only `tx_dropped`, matching the very minimal datapath in `rnpgbe_main.c`; future growth will likely need fuller stats and locking rules.
- Study notes: The mailbox fields (`fwpf_*`, `pf2fw_mbx_ctrl`, counters) explain most of the subsequent transport code.
