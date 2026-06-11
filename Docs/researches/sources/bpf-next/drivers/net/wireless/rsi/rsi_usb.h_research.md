# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_usb.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_usb.h`
- Purpose: RSI USB transport definition header. It defines USB IDs, vendor request constants, endpoint sizing, RX control blocks, and the USB-device runtime container.
- Important symbols: `RSI_USB_VENDOR_ID`, `RSI_USB_PID_9113/9116`, `struct rx_usb_ctrl_block`, `struct rsi_91x_usbdev`, plus USB-specific inline stubs `rsi_usb_check_queue_status()` and `rsi_usb_event_timeout()`. Depends on `rsi_main.h` and `rsi_common.h`.
- Integration/risk/study notes: the inline queue-status/event-timeout behavior shows USB bypasses queue fullness checks used on other buses. Risks are fixed buffer sizing (`RSI_USB_BUF_SIZE`, `RSI_MAX_RX_USB_PKT_SIZE`) and endpoint assumptions hard-coded into shared logic. Study it as the transport capability surface for USB-backed RSI devices.
