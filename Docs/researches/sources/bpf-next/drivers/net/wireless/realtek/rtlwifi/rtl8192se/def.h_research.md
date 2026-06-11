# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/def.h

Source group: `group-002871-330fefea2817`
Grouped report: `Docs/researches/groups/group-002871-330fefea2817_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/def.h`
- Purpose: chip-local constants, firmware-command enums, and descriptor helper macros/structs for RTL8192SE.
- Important symbols/configuration: queue selectors (`QSLT_*`), descriptor sizes, TX/RX descriptor accessors, RF/firmware enums (`rf_optype`, `fwcmd_iotype`), and PHY-status structs `rx_fwinfo`, `phy_sts_cck_8192s_t`.
- Dependencies: shared rate macros and kernel bit helpers; consumed by `hw.c`, `fw.c`, `trx.c`, `phy.c`, `dm.c`.
- Integration role: central SE-specific hardware contract layer.
- Risks: descriptor programming relies on exact bit semantics; `CLEAR_PCI_TX_DESC_CONTENT` preserves the next-descriptor field by design, so callers must understand chained-descriptor behavior before zeroing.
- Study notes: `fwcmd_iotype` is the key vocabulary shared between dynamic-management code and PHY/firmware command dispatch.
