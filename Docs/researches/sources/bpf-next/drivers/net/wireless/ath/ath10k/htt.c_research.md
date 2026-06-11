# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/htt.c

Source group: `group-002722-375ff7a9ab1b`
Grouped report: `Docs/researches/groups/group-002722-375ff7a9ab1b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htt.c`

Purpose: partial HTT implementation covering firmware-version-specific message type normalization, RX descriptor ops instances for multiple chip families, HTC connection/bootstrap, and basic HTT setup sequencing.

Important symbols/configuration:
- T2H message remap tables: `htt_main_t2h_msg_types`, `htt_10x_t2h_msg_types`, `htt_tlv_t2h_msg_types`, `htt_10_4_t2h_msg_types`. These normalize firmware-specific numeric message ids into internal `enum htt_t2h_msg_type`.
- RX descriptor ops instances:
  - `qca988x_rx_desc_ops`: basic v1 layout.
  - `qca99x0_rx_desc_ops`: v1 layout plus L3 pad and MSDU-limit-error readers.
  - `wcn3990_rx_desc_ops`: v2 layout with explicit offset/getter functions.
- Connection/init/setup: `ath10k_htt_connect()`, `ath10k_htt_init()`, `ath10k_htt_setup()`, `ath10k_htt_verify_version()`.

Dependencies:
- HTC service connection through `ath10k_htc_connect_service()` and credit-flow/bundling helpers.
- Firmware capability selection through `ar->running_fw->fw_file.htt_op_version`.
- TX/RX backend selection via `ath10k_htt_set_tx_ops()` and `ath10k_htt_set_rx_ops()`.
- HTT control messages sent by helpers declared elsewhere: version request, frag-desc bank config, RX ring config, aggregation config.

Integration role:
- Binds HTT onto the HTC data service and selects wire-protocol interpretation based on firmware generation.
- Supplies hardware-specific RX descriptor accessors used later in RX processing.
- Performs early HTT handshake before TX/RX become fully operational.

Risks:
- Message remap arrays must stay aligned with firmware numeric enums; an index mismatch would silently decode wrong message types.
- `ath10k_htt_verify_version()` accepts only major versions 2 and 3, making compatibility explicitly narrow.
- `ath10k_htt_connect()` toggles credit flow based on `ath10k_hif_get_htt_tx_complete()` semantics; the naming suggests subtle behavior and is worth tracing.

Study notes:
- This file is mostly dispatch/bootstrap glue; the heavy HTT TX/RX logic lives in other translation units.
- The RX descriptor abstraction is central: v1/v2 layouts are hidden behind ops so later code can stay mostly generic.
