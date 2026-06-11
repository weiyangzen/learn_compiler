# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/htc.c

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/htc.c`
- **Purpose:** Implements the HTC control/data transport over CE pipes: skb preparation, credit-based TX flow control, trailer parsing, endpoint connection, target-ready handshake, suspend/wakeup control events, and RX/TX completion dispatch.
- **Important symbols/config:** Core send path is `ath11k_htc_send()`, which pushes an HTC header, manages endpoint credits, DMA-maps the skb, and submits via `ath11k_ce_send()`. RX handling is in `ath11k_htc_rx_completion_handler()`, including trailer parsing through `ath11k_htc_process_trailer()` and control-message handling on endpoint 0. Startup/negotiation flows are `ath11k_htc_init()`, `ath11k_htc_wait_target()`, `ath11k_htc_connect_service()`, and `ath11k_htc_start()`.
- **Dependencies/integration:** Uses Linux skb/DMA/completion primitives, HIF service-to-pipe mapping, CE send/poll/service helpers, and `ab->hw_params.credit_flow` / `supports_shadow_regs`. Endpoint callbacks (`ep_ops`) integrate HTC with WMI/HTT/control consumers.
- **Integration role:** HTC is the protocol layer between host driver subsystems and firmware services. It turns service IDs into CE pipes/endpoints, enforces per-endpoint credits, and demultiplexes RX traffic to the right consumer.
- **Risks/study notes:** Credit accounting is stateful and concurrency-sensitive, guarded by `tx_lock`; failures must restore credits and unmap DMA exactly once. EP0 handling assumes control responses are serialized through `ctl_resp`; unsolicited messages there are treated as abnormal. Study the sequence `htc_init -> wait_target -> connect_service -> start`, then separately the `send()` and `rx_completion_handler()` paths.
