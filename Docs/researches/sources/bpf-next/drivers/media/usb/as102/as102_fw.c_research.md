# Research: sources/bpf-next/drivers/media/usb/as102/as102_fw.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as102_fw.c`
- Purpose: firmware-loader implementation for AS102 devices using Intel HEX firmware blobs split into two staged files.
- Important symbols: firmware filenames (`as102_st_fw1/2`, `as102_dt_fw1/2`), `parse_hex_line()` for Intel HEX decoding, `as102_firmware_upload()` for packetization, and `as102_fw_upload()` as the public entry point.
- Dependencies/integration: uses `request_firmware()`, device-specific upload callback `bus_adap->ops->upload_fw_pkt`, and `dual_tuner` to choose firmware variants. Called from `as102_dvb_register()`.
- Risks: `parse_hex_line()` assumes newline-terminated HEX lines and minimal validation beyond leading `:`; malformed firmware could fail late. The `cmd` argument in `as102_firmware_upload()` is unused in visible code, suggesting historical API drift. Upload protocol is packet-size sensitive (`MAX_FW_PKT_SIZE`), so format changes would ripple across parser and transport.
- Study notes: EOF is encoded as a 2-byte request `{0x00, 0x03}`; normal data records use `{0x00, 0x01}` plus address and payload. There is an intentional `mdelay(100)` between part 1 and part 2.
