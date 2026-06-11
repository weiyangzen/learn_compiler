# Research: sources/bpf-next/drivers/input/touchscreen/goodix.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/goodix.c`
- Purpose: main Goodix I2C touchscreen driver for older GT9x/GT1x families; handles probe, config loading, IRQ/poll input reporting, pen events, GPIO/reset sequencing, ACPI quirks, and suspend/resume.
- Important symbols: `goodix_ts_data` state is populated here; per-chip behavior comes from `goodix_chip_data` tables (`config_addr`, `config_len`, checksum callbacks). Input path flows through `goodix_ts_read_input_report()`, `goodix_process_events()`, touch/pen reporters, then IRQ or polling handlers.
- Dependencies/integration: uses helpers declared in `goodix.h` and firmware-upload hooks from `goodix_fwupload.c`; depends on regulators, GPIO descriptors, ACPI/OF/DMI matching, Linux input MT APIs, and asynchronous `request_firmware_nowait()` for config blobs.
- Risks/study notes: many hardware-specific branches hinge on `irq_pin_access_method`; async config callback ignores `goodix_configure_dev()` return value; resume may re-send config after version mismatch; DMI quirks alter packet size and axis inversion, so behavior is platform-sensitive.
