# Research: sources/bpf-next/drivers/usb/misc/isight_firmware.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/isight_firmware.c`
- Purpose: loads extracted firmware into pre-boot Apple iSight USB cameras so they can disconnect and later reattach as standard UVC-like devices.
- Important symbols/config: only matches `05ac:8300`, expects firmware file `isight.fw`, uses a 50-byte staging buffer, and watches for a record header with `len == 0x8001` as termination.
- Dependencies: generic firmware loader, raw USB vendor control writes to request `0xa0`, and basic buffer parsing logic over the firmware blob.
- Integration role: `probe()` is the loader; it does not keep runtime state and exists purely to push firmware then let the device re-enumerate.
- Risks: `release_firmware(firmware)` is called unconditionally even if `request_firmware()` failed and `firmware` was never initialized in visible code; parsing is custom and trusts the on-disk format; all failures collapse to `-ENODEV`.
- Study notes: the firmware format here is not Intel HEX; each chunk carries its own length and destination request/address header.
