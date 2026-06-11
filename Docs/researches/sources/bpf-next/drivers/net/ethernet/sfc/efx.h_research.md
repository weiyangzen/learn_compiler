# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx.h`
- Purpose: central public driver header for common TX/RX dispatch, queue sizing macros, filter wrappers, MTD glue, representor attach/detach helpers, and miscellaneous inline helpers.
- Key symbols: `efx_enqueue_skb()` and `efx_rx_flush_packet()` use `INDIRECT_CALL_*` to switch between generic and EF100-specific fast paths; queue sizing macros `EFX_RXQ_MIN_ENT`, `EFX_TXQ_MIN_ENT()`, `EFX_TXQ_MAX_ENT()`; filter wrapper inlines; `efx_device_detach_sync()` / `efx_device_attach_if_not_resetting()`.
- Dependencies: includes `ef100_rx.h`, `ef100_tx.h`, `efx_common.h`, `filter.h`, and Linux indirect-call wrapper support.
- Integration role: common include point used across the driver to hide per-NIC dispatch details.
- Risks: queue sizing depends on NIC-specific descriptor limits; representor attach/detach ordering is encoded in inline helpers and easy to overlook during reset/open/close analysis.
- Study notes: this file is the best map of which operations are generic and which are hardware-specialized through `efx->type`.
