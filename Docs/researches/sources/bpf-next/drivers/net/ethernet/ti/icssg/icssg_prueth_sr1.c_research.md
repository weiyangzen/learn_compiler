# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth_sr1.c

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth_sr1.c`
- Purpose: SR1.0-specific driver variant with a different firmware ABI and lifecycle: per-port PRU/RTU boot, management RX flows for command responses and TX timestamps, SR1 config block layout, and simpler EMAC-only operation.
- Important symbols: `icssg_config_sr1()` writes `struct icssg_sr1_config` into shared RAM; `emac_send_command_sr1()` sends firmware commands as management packets over the highest-priority TX channel; `emac_adjust_link_sr1()` updates RGMII/IPG and sends speed/duplex commands; `prueth_process_rx_mgm()` services management RX queues.
- Dependencies/config: reuses common DMA, stats, PHY, and MII helper layers, but uses SR1 constants from `icssg_config.h` and a dedicated built-in firmware-name table `icssg_sr1_emac_firmwares`.
- Integration role: parallel implementation for older silicon where firmware capabilities differ materially from SR2+. Notably there is no switchdev/bridge/HSR path here, and timestamp responses come through management RX rather than the non-SR1 queue protocol.
- Risks: `emac_send_command_sr1()` returns the raw completion-timeout value rather than normalizing to errno, so callers must interpret `0`/nonzero carefully; `prueth_process_rx_mgm()` replenishes the regular RX channel (`&emac->rx_chns`) after consuming from `rx_mgm_chn`, which is unusual and worth double-checking; only one user TX queue is exposed because multiple channels caused timeouts.
- Study notes: this file is best read as a separate driver sharing common helpers, not as a small delta; SR1 link handling omits explicit port-state enable/disable mailbox commands seen in the newer driver.
