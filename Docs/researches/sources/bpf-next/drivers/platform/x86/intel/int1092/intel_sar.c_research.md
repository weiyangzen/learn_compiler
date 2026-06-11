# Research: sources/bpf-next/drivers/platform/x86/intel/int1092/intel_sar.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int1092/intel_sar.c`
- Purpose: reads modem SAR configuration/device-mode data from ACPI DSM and exposes current state through sysfs.
- Important symbols: `update_sar_data()`, `parse_package()`, `sar_get_device_mode()`, `sar_get_data()`, attributes `intc_data` and `intc_reg`, ACPI notify handler for `SAR_EVENT`.
- Dependencies/integration: `intel_sar.h` data model, ACPI DSM UUID/method IDs, platform device sysfs group.
- Risks/study notes: malformed per-mode packages are skipped rather than failing whole parse; ownership is manual `kzalloc`/`kfree`, so cleanup correctness matters on probe failure and remove.
