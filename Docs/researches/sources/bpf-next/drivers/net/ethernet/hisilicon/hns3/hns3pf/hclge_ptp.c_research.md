# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_ptp.c

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_ptp.c`
Purpose: PF-side PTP hardware clock implementation, covering PHC registration, timestamp configuration, TX/RX timestamp handling, cycle/time adjustment, and interrupt/firmware mode programming.

Important symbols/configuration: `hclge_ptp_adjfine`, `hclge_ptp_adjtime`, `hclge_ptp_gettimex`, `hclge_ptp_settime`, timestamp data-path hooks `hclge_ptp_set_tx_info`, `hclge_ptp_clean_tx_hwts`, `hclge_ptp_get_rx_hwts`, and lifecycle/config entry points `hclge_ptp_init`, `hclge_ptp_uninit`, `hclge_ptp_get_cfg`, `hclge_ptp_set_cfg`, `hclge_ptp_get_ts_info`, `hclge_ptp_cfg_qry`.

Dependencies: Linux PTP core (`ptp_clock_info`, `ptp_clock_register`), socket buffer timestamp helpers, kernel hwtstamp config types, MMIO via `readl`/`writel`, and PTP register definitions from `hclge_ptp.h`.

Integration role: this is the PHC backend for the driver. It programs device registers directly for current time/cycle tuning and ties netdev timestamp configuration to the hardware. Data-plane TX/RX paths call into the lightweight skb helpers here.

Risks: TX timestamping is effectively single-flight, guarded by `HCLGE_STATE_PTP_TX_HANDLING`; concurrent timestamp requests are dropped and counted as skipped. Several operations rely on mixing register reads with software locking to construct consistent timestamps. Failure in init destroys the just-created clock immediately.

Study notes: there are two layers of enablement: device capability bit (`HNAE3_DEV_SUPPORT_PTP_B`) and runtime state bit (`HCLGE_STATE_PTP_EN`). RX filter mapping collapses many user requests into broader hardware modes. `hclge_ptp_adjtime` falls back to full settime for deltas larger than the nsec adjustment mask.
