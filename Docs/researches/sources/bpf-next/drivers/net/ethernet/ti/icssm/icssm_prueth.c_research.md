# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth.c

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth.c`
- Main ICSSM PRU Ethernet platform/netdev driver. It sets up PRUSS memory windows, programs shared/DRAM/OCMC queue layouts, boots PRU firmware via remoteproc, exposes one netdev per enabled DT port, and switches between dual-EMAC and switch firmware modes.
- Important symbols: `queue_infos`/`queue_descs` define the firmware-visible ring layout; `icssm_prueth_hostconfig()`, `icssm_prueth_mii_init()`, `icssm_prueth_emac_config()` program RAM/register state; `icssm_emac_ndo_open/stop/start_xmit/set_rx_mode()` are the data-path netdev ops; `icssm_prueth_probe()/remove()` own lifetime and DT parsing.
- Dependencies: Linux netdev/PHY/NAPI APIs, PRUSS/PRU remoteproc APIs, `regmap` access to `mii_rt`, shared-memory ABI from `icssm_switch.h`, multicast/VLAN offsets from `icssm_vlan_mcast_filter_mmap.h`, switch-mode helpers in `icssm_prueth_switch*.{c,h}`, and IEP/PTP helpers from `icss_iep.h` / `icssm_prueth_ptp.h`.
- Integration role: this file is the glue between Linux networking and TI PRU firmware. The queue offsets, MAC/port status writes, PRU constant-table programming, and PTP shared-memory initialization are all firmware ABI.
- Risks/study notes: queue math and buffer-descriptor pointer updates are tightly coupled to firmware constants; `icssm_parse_packet_info()` never fills the `shadow` field even though the struct has one; TX backpressure uses an hrtimer retry instead of completion signaling; link adjustment always applies `TX_CLK_DELAY_100M`, so speed-specific tuning appears limited in the visible code.
