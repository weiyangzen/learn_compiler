# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723du.c

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723du.c`
Purpose: USB bus glue for RTL8723DU and one listed Edimax device.

Important symbols/configuration:
- `rtw_8723du_id_table[]` matches Realtek VID/PID `0xd723` and Edimax `0x7392:0xd611`, both pointing to `&rtw8723d_hw_spec`.
- Probe delegates to `rtw_usb_probe`; disconnect uses `rtw_usb_disconnect`.

Dependencies:
- Linux USB subsystem and common `usb.h`.
- `rtw8723d_hw_spec`.

Integration role:
- Registers the USB frontend for 8723D-based USB devices.

Risks:
- USB ID coverage is explicit and limited to listed devices.
- Like the other bus wrappers, all functional correctness depends on the shared chip spec matching the actual silicon.

Study notes:
- The only local logic is the trivial probe wrapper; this file exists mainly for USB ID binding and module metadata.
