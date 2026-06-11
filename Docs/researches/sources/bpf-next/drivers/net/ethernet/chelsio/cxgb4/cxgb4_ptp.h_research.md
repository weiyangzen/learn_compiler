# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ptp.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ptp.h`
- Purpose: public constants and small helpers for cxgb4 PTP support.
- Important symbols/config: `MAX_PTP_FREQ_ADJ`, `PTP_CLOCK_MAX_ADJTIME`, packet bounds `PTP_MIN_LENGTH`, `PTP_IN_TRANSMIT_PACKET_MAXNUM`, UDP port `PTP_EVENT_PORT`; `enum ptp_rx_filter_mode`; inline TX flag helpers `cxgb4_xmit_with_hwtstamp()` and `cxgb4_xmit_hwtstamp_pending()`.
- Dependencies: `struct sk_buff`, `struct net_device`, forward decls for `adapter` and `port_info`.
- Integration role: declares the PTP control surface used by the main driver and TX/RX paths.
- Risks: header exposes raw size/port heuristics that packet classification in `.c` relies on; if firmware/hardware semantics change these constants must stay aligned.
- Study notes: useful starting point for understanding which capabilities are supported at all: only basic TX/RX timestamping and PHC ops are exposed.
