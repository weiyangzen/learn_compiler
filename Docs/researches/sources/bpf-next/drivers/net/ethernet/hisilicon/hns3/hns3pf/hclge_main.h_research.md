# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.h

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.h`
Purpose: central PF-side driver contract for `hclge`, defining MMIO register layout, hardware limits, driver state, traffic-management/FD/PTP/VLAN/mailbox-related data structures, and cross-file function prototypes.

Important symbols/configuration: register bases and offsets (`HCLGE_VECTOR_*`, `HCLGE_RING_*`, `HCLGE_GRO_EN_REG`, reset registers), hard limits (`HCLGE_MAX_PF_NUM`, `HCLGE_RSS_IND_TBL_SIZE`, `MAX_FD_FILTER_NUM`, `HCLGE_VPORT_NUM`), device/vport state enums, MAC/PTP/FEC/FD/TM structs, and the main ownership objects `struct hclge_dev` and `struct hclge_vport`.

Dependencies: Linux net/core facilities (`phy`, `devlink`, timers, workqueues, kfifo, VLAN helpers), shared HNS3 headers (`hnae3.h`, `hclge_cmd.h`, `hclge_comm_*`, `hclge_ptp.h`), and firmware/command queue conventions exposed through those headers.

Integration role: every PF implementation file here hangs off `hclge_dev`/`hclge_vport`; mailbox, MDIO, PTP, register dump, and TM code all consume these fields and constants. The header also defines the ABI between modules via function prototypes and struct layouts.

Risks: this file is layout-critical. Many offsets/macros implicitly match firmware and MMIO layout; any drift breaks device programming. Large stateful structs mix locks, bitmaps, timers, and deferred work, so concurrency assumptions are distributed rather than localized. `#pragma pack(1)` around `struct hclge_vf_vlan_cfg` signals wire-format sensitivity.

Study notes: track `hclge_dev.state`, `reset_*`, `tm_info`, `rss_cfg`, and `vport[]` first; they are the control-plane backbone. FD rule modeling is nontrivial but clearly split into tuple/mask/action/config pieces. `hclge_read_dev`/`hclge_write_dev` are the core MMIO access wrappers.
