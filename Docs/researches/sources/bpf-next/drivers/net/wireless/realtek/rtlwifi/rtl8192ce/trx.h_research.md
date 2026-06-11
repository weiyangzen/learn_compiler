# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/trx.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/trx.h`
- Purpose: descriptor ABI header for RTL8192CE PCIe TX/RX rings.
- Important symbols: descriptor sizes (`TX_DESC_SIZE`, `RX_DESC_SIZE`, `USB_HWDESC_HEADER_LEN` despite PCIe usage), inline bitfield accessors for TX/RX descriptors, packed layout structs `tx_desc_92c`, `rx_desc_92c`, `rx_fwinfo_92c`, and exported CE TRX entry points.
- Dependencies: relies on kernel endian/bitfield helpers like `le32p_replace_bits()` and `le32_get_bits()`, plus shared rtlwifi types such as `rtl_tcb_desc` and `rtl_stats`.
- Integration role: establishes the binary contract between driver code and device DMA descriptors; all CE TRX code writes through these helpers instead of open-coded shifts.
- Risks: duplicated packed C bitfield structs plus inline mask accessors create two representations of the same hardware format; comments/constant names are somewhat transport-mixed (`USB_HWDESC_HEADER_LEN`), which can mislead maintenance.
- Study notes: the inline helpers are the authoritative write/read interface used by `trx.c`; the packed structs are useful as documentation, but the driver mostly manipulates raw `__le32 *`.
