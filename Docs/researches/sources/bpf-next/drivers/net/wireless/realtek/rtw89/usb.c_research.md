# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/usb.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/usb.c`
- Purpose: USB HCI backend for `rtw89`, covering register access, TX/RX URB handling, endpoint discovery, and probe/disconnect flow.
- Important symbols: `rtw89_usb_vendorreq()` for control transfers, `rtw89_usb_ops_{read,write}{8,16,32}()`, `rtw89_usb_ops_tx_write()`, `rtw89_usb_ops_tx_kick_off()`, RX worker/resubmit path, `rtw89_usb_probe()`, `rtw89_usb_disconnect()`, and `rtw89_usb_ops` vtable.
- Dependencies: Linux USB core, `txrx.h` descriptor definitions, chip callbacks like `rtw89_chip_fill_txdesc*()`, core RX/TX-report helpers, and generic HCI operation slots consumed by the common core.
- Integration role: installs itself as `rtwdev->hci.ops`, chooses DLE type from USB speed, performs MAC pre/post init quirks, allocates RX/TX resources, and connects bulk pipes to `rtw89_core_rx()` and tx-status completion.
- Implementation details: TX queues are per DMA channel and bounded by `RTW89_USB_MAX_TX_URBS_PER_CH`; RX uses reusable SKB pools plus a BH/per-CPU workqueue to parse possibly aggregated USB frames using chip-provided RX descriptor parsing.
- Risks: unplug/error handling is distributed via `RTW89_FLAG_UNPLUGGED` and `continual_io_error`; RX parsing trusts `desc_info.offset/rxd_len/pkt_size` enough to slice aggregated buffers; many HCI ops remain `NULL`, so common code must tolerate a USB-minimal backend.
- Study notes: special cases worth reading closely are CMAC register reads via `rtw89_usb_read_cmac()`, the “avoid multiple of 512” firmware-command padding rule, and generation-specific RX aggregation register programming.
