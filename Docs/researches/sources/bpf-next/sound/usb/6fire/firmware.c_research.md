# Research: sources/bpf-next/sound/usb/6fire/firmware.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/firmware.c`
- Purpose: firmware loader for the 6Fire device, including Intel HEX parsing for EZ-USB firmware and bit-reversed FPGA bulk upload.
- Important symbols: `MODULE_FIRMWARE(...)` declares three firmware blobs; `usb6fire_fw_ihex_*` parse/validate ihex records; `usb6fire_fw_ezusb_upload()` stops CPU, writes records, optional postdata, then resumes CPU; `usb6fire_fw_fpga_upload()` streams bit-reversed FPGA data; `usb6fire_fw_init()` reads device state and runs the correct stage.
- Dependencies/config: uses firmware API, control/bulk USB transfers, `bitrev8`, and a hardcoded `known_fw_versions` whitelist.
- Integration role: mandatory pre-ALSA bring-up step in `chip_probe()`.
- Risks: only type-00/type-01 ihex records are accepted; any other ihex record type hard-fails; version matching checks only two bytes; hardcoded endpoint max packet payload array must stay in sync with PCM definitions.
- Study notes: state machine is explicit: `0x01` means loader firmware missing, `0x02` means FPGA/app firmware missing, `0x03` means runtime firmware active.
