# Research: sources/bpf-next/drivers/ipack/ipack.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/ipack/ipack.c`
- Purpose: IndustryPack bus core implementing bus registration, driver matching, device lifetime, ID-ROM parsing, modalias/sysfs exposure, and CRC validation.
- Important symbols: `ipack_bus_type`, `ipack_bus_register()` / `ipack_bus_unregister()`, `ipack_driver_register()`, `ipack_device_init()` / `add()` / `del()`, `ipack_device_read_id()`, `ipack_parse_id1()` / `ipack_parse_id2()`.
- Dependencies/integration: relies on `linux/ipack.h`, generic device/driver core, IDA for bus numbering, and carrier-provided bus ops (`set_clockrate`, `reset_timeout`) to safely read module ID PROMs.
- Behavior notes: detects two ID formats, copies the full PROM, computes its own CRCs, exports modalias strings, and optionally switches devices to 32 MHz if their ID flags permit it.
- Risks/study notes: `modalias_show()` emits `ipac:` while uevent emits `ipack:`; CRC/parsing logic is central to device-driver binding correctness; device release frees `dev->id` then delegates to carrier/device-specific release.
