# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/usb.c

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/usb.c`
- Purpose: USB bus backend for `brcmfmac`, covering device probe/disconnect, firmware download over Broadcom bootrom control/bulk transfers, runtime control/data URB handling, suspend/resume, and registration of the USB driver.
- Important symbols/config: `brcmf_usbdev_info` is the main per-device state container; `brcmf_usb_bus_ops` wires this transport into the common bus layer; firmware selection is driven by `BRCMF_FW_DEF`, `brcmf_usb_fwnames`, and `brcmf_usb_prepare_fw_request`; bootrom protocol constants (`DL_*`, `TRX_*`, `BRCMF_POSTBOOT_ID`) define the download handshake and TRX validation.
- Dependencies/integration: integrates with Linux USB core (`usb_driver`, URBs, autosuspend APIs), the common `brcmfmac` bus/core/firmware stack (`brcmf_alloc`, `brcmf_attach`, `brcmf_fw_get_firmwares`, `brcmf_bus_change_state`), and BCDC protocol hooks (`brcmf_proto_bcdc_txcomplete`, `brcmf_proto_bcdc_txflowblock`).
- Risks: control path serializes with a single `ctl_op` bit and shared `ctl_urb`, so timeout/error handling is sensitive; asynchronous firmware load plus disconnect is explicitly synchronized with `dev_init_done`, indicating a real race surface; `brcmf_usb_dl_send_bulk()` returns `(ret == 0)`, so callers treat `0` as success and nonzero as failure, which is easy to misread.
- Study notes: trace the lifecycle `probe -> brcmf_usb_probe_cb -> dlneeded/fw download or attach -> brcmf_usb_up`; separate the bootrom path (`brcmf_usb_dl_*`) from runtime I/O (`brcmf_usb_tx`, `brcmf_usb_rx_complete`, control pkt helpers); queue management centers on `rx_freeq/rx_postq/tx_freeq/tx_postq`.
