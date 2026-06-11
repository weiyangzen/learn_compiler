# Research: sources/bpf-next/drivers/hid/hid-sjoy.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-sjoy.c`
- Purpose: SmartJoy/Super Joy adapter support, mainly optional force-feedback initialization for PS2-to-USB adapters.
- Key pieces: under `CONFIG_SMARTJOYPLUS_FF`, `struct sjoyff_device`, memless FF callback `hid_sjoyff_play()`, `sjoyff_init()`, and probe-time quirk setup from `driver_data`.
- Dependencies/integration: uses HID output reports plus `input_ff_create_memless`; probe applies HID quirks such as `HID_QUIRK_MULTI_INPUT`, `HID_QUIRK_NOGET`, and `HID_QUIRK_SKIP_OUTPUT_REPORTS`.
- Risks/study notes: FF setup assumes output report ordering/counts rather than named reports. `sjoyff_init()` return value is ignored in `sjoy_probe()`, so FF failures do not fail device bring-up.
