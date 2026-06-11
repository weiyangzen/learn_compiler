# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_ptp.h

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_ptp.h`
Purpose: public PTP register map, configuration bit definitions, state container, and exported PF PTP API.

Important symbols/configuration: register offsets under `HCLGE_PTP_REG_OFFSET`, timestamp/time/cycle masks, flag bits (`HCLGE_PTP_FLAG_EN/TX_EN/RX_EN`), runtime structs `hclge_ptp_cycle` and `hclge_ptp`, firmware command payloads `hclge_ptp_int_cmd` and `hclge_ptp_cfg_cmd`, and the helper `hclge_ptp_get_hdev`.

Dependencies: Linux PTP/kernel timestamp headers and forward declarations for `hclge_dev`.

Integration role: defines the ABI shared between PTP implementation and the rest of the driver, especially the `hdev->ptp` layout and the register/command fields used by `hclge_ptp.c`.

Risks: register bit positions are hardware ABI. The `hclge_ptp` struct mixes data-plane counters, TX skb ownership, and lock-protected MMIO state, so consumers must respect those concurrency boundaries.

Study notes: `ptp_cfg` mirrors firmware configuration while `flags` track local enablement. The `ptp_clock_info` callbacks are embedded directly in `struct hclge_ptp`, making this header central to understanding callback-to-device resolution.
