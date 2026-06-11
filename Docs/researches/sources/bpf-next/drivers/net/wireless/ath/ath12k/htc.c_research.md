# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/htc.c

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/htc.c`
- Purpose: HTC control/data transport implementation over CE. It allocates/skews SKBs for HTC framing, manages endpoint state and credits, sends control/service-connect messages, parses trailers/credit reports, and dispatches RX completions.
- Important symbols:
  - buffer/header prep: `ath12k_htc_alloc_skb()`, `ath12k_htc_build_tx_ctrl_skb()`, `ath12k_htc_prepare_tx_skb()`;
  - send path: `ath12k_htc_send()` handles optional credit accounting, DMA mapping, CE submission;
  - RX path: `ath12k_htc_rx_completion_handler()` parses HTC header/trailer, handles EP0 control messages, dispatches endpoint callbacks;
  - service lifecycle: `ath12k_htc_wait_target()`, `ath12k_htc_connect_service()`, `ath12k_htc_start()`, `ath12k_htc_init()`;
  - credit logic: `ath12k_htc_process_credit_report()`, `ath12k_htc_setup_target_buffer_assignments()`.
- Dependencies: `debug.h`, `hif.h`, CE send/poll functions, DMA mapping, SKB control block.
- Integration role: control-plane transport between host and firmware. WMI/HTT services sit on top of HTC endpoints and CE pipes.
- Risks:
  - credit accounting is lock-sensitive and partially endpoint-specific; mismatched error unwinding leaks or over-restores credits;
  - EP0 control handling depends on completion state and assumes no unsolicited control traffic except known suspend/wakeup cases;
  - service connection selectively disables credit flow control for non-WMI-control services.
- Study notes: this file is a protocol engine, not just a wrapper. Focus on EP0 sequencing, trailer parsing, and how services map to UL/DL CE pipes.
