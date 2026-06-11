# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/usb.h

Source group: `group-002879-983bcba12ef4`
Grouped report: `Docs/researches/groups/group-002879-983bcba12ef4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/usb.h`
Defines the shared rtlwifi USB transport types and macros. Key items are the device-ID helper `RTL_USB_DEVICE`, endpoint/queue sizing constants, `enum rtl_txq`, endpoint map storage, USB state macros, `struct rtl_usb` with its TX/RX callback surface and anchors/queues, and `struct rtl_usb_priv`; `_rtl_install_trx_info()` stores USB context in `ieee80211_tx_info::rate_driver_data`. Dependencies include SKB/mac80211 types plus the surrounding rtlwifi types referenced by callbacks. Integration role is the ABI for the common USB layer and any chip-specific USB interface configuration. Risks/study notes: `RTL_RX_DESC_SIZE` is `24` here, so USB consumers are explicitly using a different descriptor prefix size than the RTL8821AE PCI path, and callback contracts such as `usb_rx_segregate_hdl` / `usb_tx_post_hdl` are central to correct per-chip behavior.
