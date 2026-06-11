# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/sdio.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sdio.h`
- Purpose: SDIO register map, transport constants, SDIO-private state, and exported transport hooks.
- Important symbols: address-domain constants (`SDIO_LOCAL_OFFSET`, `WLAN_IOREG_OFFSET`), host interrupt/status bits, indirect register config bits, TXFF command-address encodings, `struct rtw_sdio`, `struct rtw_sdio_tx_data`, and `rtw_sdio_is_sdio30_supported()`.
- Dependencies: Linux SDIO forward declarations, SKB/workqueue types, and core constants such as `RTK_MAX_TX_QUEUE_NUM`.
- Integration role: provides the ABI contract between generic core code and `sdio.c`.
- Risks/study notes: many offsets encode bus domains into upper address bits; misusing raw vs bus-formatted addresses would break register access.
