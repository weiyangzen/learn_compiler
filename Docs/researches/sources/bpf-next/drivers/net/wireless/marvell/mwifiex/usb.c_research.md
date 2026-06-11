# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/usb.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/usb.c`
- Purpose: USB bus driver: probe/disconnect, suspend/resume, firmware download, URB lifecycle, USB tx/rx aggregation, multi-port selection, and `mwifiex_if_ops` implementation.
- Important symbols/configuration: `mwifiex_usb_table` enumerates supported IDs; `mwifiex_usb_recv()` classifies CMD/EVENT/DATA by interface header and endpoint; RX/TX completion handlers resubmit URBs or complete packets; `mwifiex_usb_aggr_tx_data()` and `mwifiex_usb_prepare_tx_aggr_skb()` implement USB TX aggregation with timer-based flush; `mwifiex_prog_fw_w_helper()` downloads firmware blocks over the command/event endpoint; `usb_ops` wires bus callbacks into core.
- Dependencies: Linux USB core, adapter queues/state, common tx/rx completion paths, firmware-image loading flow, and power-save helpers (`mwifiex_enable_hs`, `mwifiex_cancel_hs`).
- Integration role: hardware transport implementation for USB variants of mwifiex, including pre-firmware-download boot state and runtime packet I/O.
- Risks: many asynchronous states interact: URB pending counters, `data_sent`, port `block_status`, suspend flags, and aggregation timers. Endpoint discovery in probe is permissive for `USB8XXX_FW_READY` devices. Firmware download logic assumes specific helper protocol and uses retries/CRC responses manually. `USB8997_DEFAULT_FW_NAME` is `mrvl/usbusb8997_combo_v4.bin`, which looks worth verifying.
- Study notes: mentally split into five areas: probe/register, runtime RX, runtime TX, suspend/resume, firmware download. The TX aggregation path is the most stateful part.
