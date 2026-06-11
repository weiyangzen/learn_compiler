# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/sdio.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/sdio.h`
- Purpose: SDIO transport constants, register definitions, mailbox geometry, queue sizing, and private driver state for `sdio.c`.
- Important symbols: mailbox size/address constants (`ATH10K_HIF_MBOX_*`), RX sizing limits (`ATH10K_SDIO_MAX_BUFFER_SIZE`, `ATH10K_SDIO_MAX_RX_MSGS`), sleep-control registers, `enum sdio_mbox_state`, and transport structs such as `ath10k_sdio`, `ath10k_sdio_bus_request`, `ath10k_sdio_rx_data`, and IRQ register shadows.
- Configuration: block size is fixed at 256 bytes; buffer maximum is 4096 bytes; there are two extended mailbox regions and a dummy gap; bus request pool size is 1024.
- Dependencies: HTC constants/types, SKB/list/workqueue/timer primitives, and Linux SDIO register macros reused through ath10k-specific masks for `FIELD_PREP/GET`.
- Integration role: central shared state for the SDIO backend, including mailbox addressing per endpoint, RX packet staging, async TX queueing, interrupt shadow copies, and power/sleep state.
- Risks/study notes: the comment on `ATH10K_SDIO_MAX_BUFFER_SIZE` explicitly says “Unsure of this constant”, which marks it as a likely maintenance hotspot. Queue sizing and packed IRQ register layout must stay aligned with firmware/HTC expectations.
