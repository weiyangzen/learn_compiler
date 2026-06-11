# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/tx.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/tx.h`
- Purpose: TX descriptor ABI, queue-select enum, and TX helper declarations.
- Important symbols: packed `struct rtw_tx_desc`, bit masks for words `w0`..`w9`, `enum rtw_tx_desc_queue_select`, exported TX APIs, and inline checksum helpers `fill_txdesc_checksum_common()` / `rtw_tx_fill_txdesc_checksum()`.
- Dependencies: chip-specific checksum implementation via `chip->ops->fill_txdesc_checksum`.
- Integration role: one shared descriptor definition for all HCI backends and chip families.
- Risks/study notes: checksum logic explicitly zeroes `w7` checksum bits before XORing 16-bit words; transport-specific aggregation code may also update `w7` DMA aggregation count first.
