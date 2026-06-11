# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/trx.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/trx.h`
- Purpose: CU USB TRX constants, RX/TX descriptor bitfield helpers, USB aggregation enums, and public transport prototypes.
- Important symbols: URB counts/sizes, endpoint queue-select bits, `rx_drv_info_92c`, RX descriptor getters, TX descriptor setters including checksum field setter, and exported RX/TX entry points.
- Dependencies: shared rtlwifi/mac80211 types and endian bit helpers.
- Integration role: ABI/helper header for CU USB descriptor formatting and endpoint logic.
- Risks: descriptor helper coverage is partial and CU-specific; naming overlaps with CE/common structures can cause confusion; `RTL_RX_DESC_SIZE`/`RTL_TX_HEADER_SIZE` are used by `.c` but defined outside this header.
- Study notes: the helper split mirrors the transport: only fields needed by USB paths are exposed here.
