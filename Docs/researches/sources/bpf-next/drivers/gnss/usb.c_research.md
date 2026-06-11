# Research: sources/bpf-next/drivers/gnss/usb.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/usb.c`
Purpose: generic USB GNSS receiver driver that exposes a GNSS char device backed by bulk URBs.

Important symbols: `struct gnss_usb` stores USB endpoints and GNSS device state. `gnss_usb_rx_complete()` feeds completed bulk-in data into `gnss_insert_raw()` and resubmits the URB; `gnss_usb_open()`/`close()` start and stop the read URB; `gnss_usb_write_raw()` uses `usb_bulk_msg()` for synchronous writes. Probe locates common bulk endpoints, allocates the URB and buffer, sets GNSS type to `GNSS_TYPE_NMEA`, and registers the device.

Dependencies/integration: depends on GNSS core plus the USB stack. Device table currently only matches Sierra Wireless XM1210.

Risks/study notes: receive path drops excess data silently except for a debug message when FIFO insertion is short. Open/close are simple URB submit/kill operations; there is no power-management logic here.
