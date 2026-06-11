# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/trx.h

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/trx.h`
- Purpose: transmit/receive descriptor constants and the packed 8192DE TX descriptor ABI.
- Important symbols/config: `TX_DESC_SIZE`, `RX_DESC_SIZE`, `USB_HWDESC_HEADER_LEN`, `clear_pci_tx_desc_content`, and `struct tx_desc_92d` bitfields covering queue select, rate control, RTS/CTS, aggregation, security, DMA addresses, and next-descriptor pointers.
- Dependencies: used by `trx.c` and likely shared descriptor accessor macros from common rtlwifi code.
- Integration role: documents the binary layout that software writes and hardware consumes.
- Risks: packed bitfield structs are compiler- and endianness-sensitive, so the code mostly relies on accessor macros; any direct struct interpretation outside this pattern would be fragile.
- Study notes: the first 40 bytes are the meaningful programmed descriptor region; `clear_pci_tx_desc_content` intentionally zeros only up to `TX_DESC_NEXT_DESC_OFFSET`.
