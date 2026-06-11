# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_sdio.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_sdio.h`
- Purpose/role: SDIO-specific HAL helpers for TX page/OQT accounting. Key APIs are `rtw_hal_sdio_{max_txoqt_free_space,query_tx_freepage,update_tx_freepage}`, `rtw_hal_set_sdio_tx_max_length`, `rtw_hal_get_sdio_tx_max_length`, and `ffaddr2deviceId`.
- Risks/study: these helpers feed queue-to-pipe/page scheduling, so off-by-one errors can wedge transmission. The closing comment references `__RTW_LED_H_`, which is only a comment mismatch but signals copied legacy code.
