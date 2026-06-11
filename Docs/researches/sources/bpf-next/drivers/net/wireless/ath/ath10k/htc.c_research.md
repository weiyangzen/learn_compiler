# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/htc.c

Source group: `group-002722-375ff7a9ab1b`
Grouped report: `Docs/researches/groups/group-002722-375ff7a9ab1b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htc.c`

Purpose: implementation of HTC, the host-target control protocol layered over HIF. It handles endpoint setup, credit-based TX flow control, control message handshake, optional TX bundling for HL devices, RX trailer parsing, and endpoint callback dispatch.

Important symbols/configuration:
- TX path: `ath10k_htc_send()`, `ath10k_htc_prepare_tx_skb()`, `ath10k_htc_consume_credit()`, `ath10k_htc_release_credit()`, `ath10k_htc_notify_tx_completion()`.
- RX path: `ath10k_htc_rx_completion_handler()`, `ath10k_htc_process_trailer()`, `ath10k_htc_process_credit_report()`, lookahead helpers.
- Control/init: `ath10k_htc_wait_target()`, `ath10k_htc_connect_service()`, `ath10k_htc_start()`, `ath10k_htc_init()`.
- HL-specific bundling: `ath10k_htc_send_bundle_skbs()`, `ath10k_htc_send_bundle()`, `ath10k_htc_bundle_tx_work()`, `ath10k_htc_tx_complete_work()`.
- PKTLOG service hookup: `ath10k_htc_pktlog_connect()`.

Dependencies:
- Uses HIF transport via `ath10k_hif_tx_sg()`, `ath10k_hif_map_service_to_pipe()`, `ath10k_hif_send_complete_check()`.
- Uses Linux DMA/SKB/workqueue/completion/spinlock primitives extensively.
- Relies on protocol layouts from `htc.h` and device policy in `ar->hw_params` / `ar->bus_param`.

Integration role:
- Sits between the bus-specific HIF and higher WMI/HTT services.
- Establishes endpoint-to-service mapping and per-endpoint callbacks used later by HTT and control paths.
- Converts raw HIF completions into endpoint-specific completion handlers.

Risks:
- `ath10k_htc_build_tx_ctrl_skb()` reserves a hard-coded 20 bytes with a `FIXME`; alignment or headroom assumptions are historical and fragile.
- TX completion includes a hardware workaround: delayed unmap on a specific pipe to avoid SMMU faults. This is timing-sensitive and hardware-specific.
- Trailer parsing is defensive but permissive on unknown record ids; forward compatibility is good, but malformed record length handling is critical.
- Credit callbacks are invoked outside/inside `tx_lock` transitions; any callback assumptions about lock state must match this pattern.

Study notes:
- The pseudo-control endpoint (`ATH10K_HTC_SVC_ID_RSVD_CTRL`) is a special host-side shortcut and not a normal firmware service.
- Flow control is deliberately enabled only for WMI control unless overridden; most services disable it in connect flags.
- HL bundling is a separate execution mode, not a general fast path.
