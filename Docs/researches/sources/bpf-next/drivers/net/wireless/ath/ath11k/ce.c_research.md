# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/ce.c

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/ce.c`
- Purpose: Copy Engine implementation for host<->firmware transport rings: CE topology tables, ring allocation/setup, TX/RX descriptor handling, completion processing, shadow-register workarounds, and buffer replenishment.
- Important symbols/config: `ath11k_host_ce_config_*[]` are hardware-specific CE layouts and callbacks; `ath11k_ce_send()` posts TX descriptors; `ath11k_ce_recv_process_cb()` and `ath11k_ce_tx_process_cb()` drain completions; `ath11k_ce_init_ring()` programs HAL SRNG params including MSI thresholds; `ath11k_ce_get_shadow_config()` composes CE shadow-register config after non-CE SRNGs.
- Dependencies: HAL SRNG APIs, HTC/WMI/DP callbacks, DMA mapping, sk_buffs, timers, and `ab->hw_params` for ring counts, CE attributes, shadow-register support, and credit-flow quirks.
- Integration role: This is the low-level transport substrate used by core/HIF startup. `ath11k_core_qmi_firmware_ready()` initializes CE pipes, `ahb.c`/PCI code wires CE interrupts, and HTC/WMI/HTT traffic flows through CE callbacks defined in the per-hardware config tables.
- Risks: Buffer ownership is subtle: RX completions unmap then hand SKBs to callbacks, while retry logic relies on `rx_replenish_retry`. Interrupt-disabled CEs depend on polling thresholds (`ATH11K_CE_USAGE_THRESHOLD`), so completion starvation is possible if callers do not keep servicing them. Shadow-timer workaround is hard-coded to CE4.
- Study notes: Follow one RX path end-to-end: `ath11k_ce_rx_post_pipe()` -> firmware fills buffer -> status ring -> `ath11k_ce_completed_recv_next()` -> callback. Then compare with TX in `ath11k_ce_send()` and `ath11k_ce_completed_send_next()`.
