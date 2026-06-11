# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio.h`
- Purpose: SDIO register/bitfield definitions and the parsed interrupt layout used by the SDIO transport.
- Important symbols/integration: `MCR_*`, `WHLPCR_*`, `WHIER_*`, queue count masks, mailbox registers, `enum mt76_connac_sdio_ver`, and `struct mt76s_intr`; `sdio.c` and `sdio_txrx.c` consume these heavily. Risks/study notes: comments distinguish CONNAC vs CONNAC2-only fields, so transport code must branch correctly on `hw_ver`.
