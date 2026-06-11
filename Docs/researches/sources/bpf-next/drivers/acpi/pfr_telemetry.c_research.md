# Research: sources/bpf-next/drivers/acpi/pfr_telemetry.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pfr_telemetry.c`
Purpose: ACPI Platform Firmware Runtime Telemetry driver. It exposes firmware telemetry logs to userspace through per-device misc nodes plus `ioctl`/`mmap`.

Important symbols/configuration:
- ACPI `_DSM` GUID `pfrt_log_guid` identifies the telemetry interface.
- `struct pfrt_log_device` holds selected log type/revision/level and miscdevice state.
- Supported DSM functions: set level, get level, get data metadata.
- User ABI comes from `<uapi/linux/pfrut.h>`.

Dependencies/integration:
- Probes ACPI HID `INTC1081` via platform driver.
- Uses `acpi_evaluate_dsm_typed()` and validates returned package layouts before copying into UAPI structs.
- Exposes misc nodes named `pfrtN` with device nodes `acpi_pfr_telemetryN`.

Risks:
- `mmap` maps firmware-provided physical memory directly after minimal validation; correctness relies on DSM metadata.
- IOCTL `SET_INFO` partially applies fields: invalid log level/type/revid inputs are ignored rather than rejected unless DSM call fails.
- Return object shape validation is manual and repetitive; firmware deviations fail with generic errors.

Study notes:
- `GET_DATA_INFO` returns two chunk addresses/sizes plus rollover/reset counters, but `mmap` only uses `chunk2` base and `max_data_size`.
- Writes are disallowed in mappings by clearing `VM_MAYWRITE`.
- Device indices come from `IDA`, released through managed cleanup.
