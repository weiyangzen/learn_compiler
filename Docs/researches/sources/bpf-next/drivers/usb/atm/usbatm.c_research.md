# Research: sources/bpf-next/drivers/usb/atm/usbatm.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/atm/usbatm.c`
- Purpose: shared USB ATM/xDSL core implementing URB management, ATM AAL5 cell reassembly/segmentation, ATM device registration, VCC tracking, heavy-init threading, and disconnect cleanup.
- Important symbols: `struct usbatm_vcc_data`, `struct usbatm_control`, `usbatm_usb_probe()`, `usbatm_usb_disconnect()`, `usbatm_atm_init()`, `usbatm_rx_process()`, `usbatm_tx_process()`, `usbatm_extract_one_cell()`, `usbatm_write_cells()`.
- Dependencies/integration: mini-drivers supply a `struct usbatm_driver` from `usbatm.h`; core allocates RX/TX URBs, schedules tasklets, creates ATM devices, and delegates hardware-specific bind/heavy_init/atm_start/atm_stop/unbind hooks.
- Risks/study notes: concurrency is spread across tasklets, timers, a heavy-init kthread, ATM callbacks, and disconnect serialization; correctness depends on careful teardown ordering; AAL5 handling assumes cell/padding layout from driver-provided `rx_padding`/`tx_padding`; init rejects kernels where the custom skb control block would overflow `skb->cb`.
