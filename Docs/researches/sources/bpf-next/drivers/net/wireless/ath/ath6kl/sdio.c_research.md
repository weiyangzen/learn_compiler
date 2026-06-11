# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/sdio.c

Source group: `group-002751-e7a5cd6f70e8`
Grouped report: `Docs/researches/groups/group-002751-e7a5cd6f70e8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/sdio.c`
- Purpose: SDIO HIF implementation for ath6kl. It provides synchronous/asynchronous SDIO I/O, BMI/diag access, scatter-gather support, IRQ handling, suspend/resume, and SDIO probe/remove.
- Important symbols/config: `struct ath6kl_sdio` owns `bus_request` pools, DMA bounce buffer, scatter request pool, async write queue, IRQ waitqueue, and `is_disabled` power state. `ath6kl_sdio_ops` exports the transport vtable used by core/init logic. Scatter can be real-SG or “virtual scatter” using a contiguous aligned buffer if host segment limits are too small.
- Dependencies: uses Linux MMC/SDIO APIs (`sdio_*`, `mmc_wait_for_req`, CMD52/CMD53 formatting), tracepoints from `trace.h`, target register constants from `target.h`, and core callbacks like `ath6kl_hif_rw_comp_handler()` and `ath6kl_hif_intr_bh_handler()`.
- Integration role: this is the transport backend for mailbox-based HTC (`ATH6KL_HTC_TYPE_MBOX`). Probe allocates the transport object, creates the ath6kl core, assigns HIF ops, configures block size/IRQ mode, and then core init takes over. Suspend/resume integrate cfg80211 power states with SDIO host PM flags.
- Risks: several address “fixups” around mailbox writes are labeled as ugly workarounds and are protocol-critical. Async queue shutdown must coordinate with bus request recycling and scatter completion. `ath6kl_sdio_stop()` asserts a fixed scatter free-queue depth (`WARN_ON(... != 4)`), which is brittle if allocation strategy changes. Bounce-buffer usage serializes unaligned/non-DMA-safe accesses with a mutex and can become a bottleneck.
- Study notes: understand three layers separately: `ath6kl_sdio_io()` for primitive transfers, window/BMI helpers for early boot access, and scatter/async queueing for runtime HTC traffic. The suspend path is also important because it chooses among WoW, deep sleep, and cut-power based on host PM capabilities and cfg80211 result codes.
