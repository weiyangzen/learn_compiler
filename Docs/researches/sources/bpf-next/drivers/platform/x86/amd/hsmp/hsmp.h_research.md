# Research: sources/bpf-next/drivers/platform/x86/amd/hsmp/hsmp.h

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/hsmp.h`
- Purpose: shared HSMP internal interface and core state definitions.
- Key symbols/config: `struct hsmp_mbaddr_info`, `struct hsmp_socket`, `struct hsmp_plat_device`; constants for device names, ACPI HID, protocol-visible metric-table filename, and driver version.
- Dependencies/integration: bridges frontend files, common core, and optional hwmon layer; conditionally declares `hsmp_create_sensor()` depending on `CONFIG_HWMON`.
- Risks/study notes: `struct hsmp_plat_device` is intentionally global/shared; transport abstraction is the `amd_hsmp_rdwr` callback.
