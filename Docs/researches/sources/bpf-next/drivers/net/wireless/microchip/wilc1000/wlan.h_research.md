# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan.h

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan.h`
- Purpose: shared ABI/header for WILC core and bus backends; defines register maps, interrupt bitfields, buffer sizes, packet header layouts, queue structures, and the `wilc_hif_func` interface.
- Important symbols: register bases (`WILC_PERIPH_REG_BASE`, `WILC_SPI_REG_BASE`), chip ID constants, SDIO/SPI wake/IRQ registers, VMM/TX/RX buffer constants, packet-header bitfields, `struct txq_entry_t`, `struct rxq_entry_t`, `struct wilc_hif_func`, `is_wilc1000()` / `is_wilc3000()`.
- Dependencies/integration: included by core WLAN/config code and by bus implementations; its constants are the contract tying SPI/SDIO backends to shared chip logic.
- Risks/study notes: this file is the best starting point for tracing register semantics; duplicated `ETHERNET_HDR_LEN` define and the typo-like `IRG_*` naming are visible but stable API consumers rely on them.
