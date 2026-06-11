# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_functions.c

Source group: `group-002642-0ac9d5351d29`
Grouped report: `Docs/researches/groups/group-002642-0ac9d5351d29_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_functions.c`
- Purpose: MCDI-backed provisioning and teardown for VI resources, event queues, TX queues, RX queues, and a few hardware-function helpers.
- Important symbols/config:
  - VI allocation: `efx_mcdi_alloc_vis`, `efx_mcdi_free_vis`.
  - Event queue lifecycle: `efx_mcdi_ev_probe/init/remove/fini`.
  - TX/RX queue lifecycle: `efx_mcdi_tx_init/fini`, `efx_mcdi_rx_probe/init/fini`.
  - DMAQ teardown orchestration: `efx_fini_dmaq`.
  - Helpers: `efx_mcdi_window_mode_to_stride`, `efx_get_pf_index`.
- Dependencies:
  - Uses shared MCDI RPC layer plus NIC DMA buffer alloc/free helpers and queue/channel abstractions.
  - Command formats come from `mcdi_pcol.h`; runtime behavior depends on `efx->vport_id`, queue labels, queue memory layout, and `efx->state`.
- Integration role:
  - This is the queue/resource bring-up layer that turns driver-owned DMA buffers into firmware-visible EVQ/TXQ/RXQ instances.
  - It complements filter/RSS management by provisioning the DMA queues those filters target.
- Risks:
  - TX init mutates `tx_queue->tso_version` on `-ENOSPC` and retries without TSOv2; callers must tolerate degraded offload capability.
  - `efx_fini_dmaq()` relies on flush events and `active_queues`; if queues do not drain, shutdown times out.
  - During recovery or MC reboot paths, code skips or alters teardown assumptions (`must_realloc_vis`, `STATE_RECOVERY`).
- Study notes:
  - Queue init code is mostly command marshalling; the interesting logic is around feature flags, retries, and teardown synchronization.
  - `efx_mcdi_window_mode_to_stride()` is a small but important capability-to-MMIO-layout mapping.
