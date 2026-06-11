# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ptp.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ptp.c`
- Purpose: implements PTP/PHC support for Chelsio T5/T6, including packet classification, firmware mailbox programming, PHC registration, and TX timestamp extraction.
- Important symbols: `cxgb4_ptp_is_ptp_tx()/rx()` identify event packets; `cxgb4_ptp_read_hwstamp()` reads `MAC_PORT_TX_TS_VAL_{LO,HI}` into `adapter->ptp_tx_skb`; `cxgb4_ptprx_timestamping()`, `cxgb4_ptp_txtype()`, and `cxgb4_ptp_redirect_rx_packet()` send `FW_PTP_CMD`; PHC ops are `cxgb4_ptp_adjfine`, `cxgb4_ptp_adjtime`, `cxgb4_ptp_gettime`, `cxgb4_ptp_settime`, `cxgb4_ptp_enable`.
- Dependencies: Linux PTP core (`ptp_clock_kernel.h`), skb timestamp helpers, Chelsio firmware command layout (`fw_ptp_cmd`), register accessors `t4_read_reg()` / mailbox `t4_wr_mbox()`.
- Integration role: bridges netdev TX/RX timestamp paths and the kernel PTP clock interface; `cxgb4_ptp_init()` registers the PHC and seeds it from `ktime_get_real()`, `cxgb4_ptp_stop()` tears it down.
- Risks: `cxgb4_ptp_read_hwstamp()` assumes `adapter->ptp_tx_skb` is valid and serialized elsewhere; RX detection only inspects UDP ports and does not validate full packet structure; time adjustment thresholds split between coarse and fine firmware commands, so command semantics matter for large deltas.
- Study notes: the actual hardware clock is read/written entirely through firmware/register ABI, not Linux cyclecounter/timecounter helpers.
