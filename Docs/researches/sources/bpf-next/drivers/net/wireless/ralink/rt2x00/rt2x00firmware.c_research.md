# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00firmware.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00firmware.c`
- Purpose: generic firmware request, validation dispatch, load dispatch, and release management.
- Important symbols: `rt2x00lib_request_firmware`, `rt2x00lib_load_firmware`, `rt2x00lib_free_firmware`.
- Dependencies: Linux firmware loader, per-driver firmware name/check/load hooks in `rt2x00lib_ops`, LED helper for post-load reset.
- Integration role: shared loader used during start/probe for devices marked `REQUIRE_FIRMWARE`; bus-specific code only supplies filenames and transport-specific write logic.
- Risks: firmware version is inferred from trailing bytes `fw->data[fw->size - 4/-3]`; malformed but loadable blobs could misreport version. Validation errors all collapse to load failure after logging.
- Study notes: check/load are split: `check_firmware` returns `FW_*` status, while `load_firmware` actually programs the device.
