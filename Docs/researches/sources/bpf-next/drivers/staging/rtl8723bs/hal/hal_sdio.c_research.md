# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_sdio.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_sdio.c`
Shared SDIO transmit-resource helpers. It tracks free OQT/FIFO pages, updates page accounting after queue use, computes queue-specific maximum transfer lengths from page counts, and maps logical queue indices to device IDs. Key functions are `rtw_hal_sdio_max_txoqt_free_space`, `rtw_hal_sdio_query_tx_freepage`, `rtw_hal_sdio_update_tx_freepage`, `rtw_hal_set_sdio_tx_max_length`, and `rtw_hal_get_sdio_tx_max_length`. Dependencies: `hal_com_data`, `HAL_DEF_TX_PAGE_SIZE`, queue/device-ID macros, and `ffaddr2deviceId()`. Integration role: SDIO data-path flow control for transmit batching. Risks/study notes: locking is commented out, so callers must ensure safe serialization; free-page accounting borrows from the public queue and can underflow if the caller miscomputes `RequiredPageNum`.
