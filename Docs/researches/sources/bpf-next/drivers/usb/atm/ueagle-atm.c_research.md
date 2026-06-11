# Research: sources/bpf-next/drivers/usb/atm/ueagle-atm.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/atm/ueagle-atm.c`
- Purpose: ADI 930 / Eagle-family USB ADSL modem driver with both pre-firmware and post-firmware device flows, DSP page loading, CMV configuration, a monitor/reboot kernel thread, and sysfs statistics.
- Important symbols: `struct uea_softc`, chip/annex macros, firmware-name constants, `uea_load_firmware()`, `request_dsp()`, `uea_load_page_e1/e4()`, `uea_cmv_e1/e4()`, `uea_stat_e1/e4()`, `uea_start_reset()`, `uea_kthread()`, sysfs `stat_*` attrs.
- Dependencies/integration: layered on `usbatm`; uses request_firmware/request_firmware_nowait, interrupt URB callbacks, workqueue for DSP page delivery, waitqueues/completions for CMV acking, and a long-lived kthread for boot/state monitoring.
- Risks/study notes: this is the most stateful modem driver in the subset, with multiple chip families, two CMV formats, annex selection, optional isochronous RX, and reboot-on-error behavior; firmware integrity is explicitly checked via CRC/layout validators; probe resets the USB device and uses global per-module arrays (`altsetting`, `sync_wait`, `cmv_file`, `annex`) indexed by a global `modem_index`.
