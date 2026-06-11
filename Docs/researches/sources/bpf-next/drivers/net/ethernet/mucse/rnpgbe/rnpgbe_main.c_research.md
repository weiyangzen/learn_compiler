# Research: sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_main.c

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_main.c`
- Purpose: PCI probe/remove/shutdown and netdev lifecycle for rnpgbe.
- Important symbols/configuration: PCI ID table maps devices to `board_*`; `rnpgbe_add_adapter()` allocates an Ethernet device, maps BAR2, initializes mailbox/hardware, performs a powerup notify, syncs firmware, resets hardware, fetches MAC, and registers the netdev; `rnpgbe_xmit_frame()` currently drops all TX packets and increments `tx_dropped`.
- Dependencies: PCI core, mailbox firmware sync (`mucse_mbx_sync_fw`), chip helpers, and standard netdev registration.
- Integration role: Entry point from PCI bus into this driver family. It currently establishes a control-plane-only skeleton more than a full data path.
- Risks: `ndo_open`/`ndo_stop` are no-ops; transmit path frees every skb; there is no RX/NAPI/interrupt handling. Resource handling mixes `devm_ioremap()` with manual `free_netdev()`/PCI cleanup, which is okay but emphasizes that only some resources are device-managed.
- Study notes: The comments around power-up then sync are useful: firmware may start in low-power mode, so the mailbox handshake is staged.
