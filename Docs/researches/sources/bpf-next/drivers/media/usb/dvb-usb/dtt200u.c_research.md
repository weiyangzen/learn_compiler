# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dtt200u.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dtt200u.c`
- Purpose: DVB-USB module for WT-200U/WT-220U family devices, covering power, streaming, PID filter, NEC remote polling, and multiple firmware/device-property variants.
- Important symbols: `struct dtt200u_state`; `dtt200u_power_ctrl`, `dtt200u_streaming_ctrl`, `dtt200u_pid_filter`, `dtt200u_rc_query`, `dtt200u_frontend_attach`; five `dvb_usb_device_properties` variants (`dtt200u_properties`, `wt220u_properties`, `wt220u_fc_properties`, `wt220u_zl0353_properties`, `wt220u_miglia_properties`); `dtt200u_usb_probe`.
- Dependencies: `dtt200u_fe_attach` from `dtt200u-fe.c`, protocol constants from `dtt200u.h`, generic USB helpers, rc-core helpers (`rc_keydown`, `rc_repeat`, `rc_keyup`).
- Integration role: board/module wrapper around the custom frontend. It selects firmware and streaming endpoint per product variant and lets the DVB-USB core do generic initialization.
- Risks: `dtt200u_power_ctrl` writes length `2` while only visibly setting `data[0]`; remote checksum parsing distinguishes NEC vs NECX and will key-up on bad checksum; Miglia variant only describes cold IDs and depends on re-enumeration into another warm profile.
- Study notes: compare the property structs; most logic is shared, and the main variation is firmware and USB bulk endpoint.
