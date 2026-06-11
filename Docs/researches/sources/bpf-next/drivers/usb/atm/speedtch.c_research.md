# Research: sources/bpf-next/drivers/usb/atm/speedtch.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/atm/speedtch.c`
- Purpose: Alcatel SpeedTouch USB xDSL modem driver using `usbatm`, with two-stage firmware upload, optional isochronous mode, status polling, and interrupt-assisted line-state updates.
- Important symbols: module parameters `altsetting`, `dl_512_first`, `enable_isoc`, `sw_buffering`, `BMaxDSL`, `ModemMode`, `ModemOption`; `speedtch_upload_firmware()`, `speedtch_test_sequence()`, `speedtch_read_status()`, `speedtch_check_status()`, `speedtch_bind()/unbind()`.
- Dependencies/integration: uses `usbatm` lifecycle plus vendor-specific control/bulk transactions; claims all device interfaces, may switch altsettings, may reset the device if firmware is not already present, and drives ATM line state through polling/work/timers.
- Risks/study notes: hardware init relies on opaque “magic” vendor requests and firmware naming fallback by device revision; shutdown is concurrency-sensitive because interrupt URB and resubmit timer can reschedule each other; module parameters are snapshotted into per-device state during bind to avoid later races.
