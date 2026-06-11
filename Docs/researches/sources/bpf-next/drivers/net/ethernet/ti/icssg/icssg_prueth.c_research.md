# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth.c

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth.c`
- Purpose: main non-SR1 ICSSG Ethernet driver implementation covering firmware boot/shutdown, netdev open/stop, PHY/link handling, timestamping/PTP clockops, multicast/VLAN/FDB management, XDP/XSK support, bridge/HSR mode transitions, device-tree probe/remove, and notifier registration.
- Important symbols: `prueth_emac_common_start()/stop()` coordinate shared bring-up; `emac_adjust_link()` pushes duplex/speed/IPG/port-state changes into firmware; `emac_ndo_open()/stop()` manage DMA channels, IRQs, NAPI, firmware init, and PHY; `prueth_probe()` wires DT resources, PRUSS memories, SRAM pools, IEPs, firmware names, and per-port netdevs.
- Dependencies/config: depends on PRUSS remoteproc APIs, K3 UDMA glue, switchdev, PHY, VLAN/HSR helpers, `icssg_config.c`, classifier helpers, timestamp helpers, and `pdata` quirks (`switch_mode`, `banked_ms_ram`, `quirk_10m_link_issue`). Firmware file names come from DT and are transformed for switch/HSR/PRP modes by substring replacement.
- Integration role: central orchestrator between Linux netdev model and ICSSG firmware. It switches firmware personalities (EMAC/switch/HSR/PRP), updates hardware offload tables, and exposes XDP/XSK and timestamping to the stack.
- Risks: restart/mode-switch paths are complex and shared across both ports; many operations assume both MAC slots exist or are restartable together; HSR multicast synchronization has subtle refcount/synced-bit logic and manual post-processing because kernel address syncing does not emit all callbacks; XSK enable/disable tears down RX while interface may still be running and depends on correct port state transitions.
- Study notes: `emacs_initialized` gates shared firmware lifetime; switch mode only activates when both physical ports join the same bridge; HSR offload mode similarly requires both ports linked to the same HSR master and supported protocol version.
