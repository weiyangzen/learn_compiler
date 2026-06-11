# Research: sources/bpf-next/drivers/platform/wmi/Kconfig

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/Kconfig`
- Purpose: top-level configuration for ACPI WMI core.
- Important config: `ACPI_WMI` depends on `ACPI && X86`, selects `NLS`; `ACPI_WMI_LEGACY_DEVICE_NAMES` restores old GUID-based naming and may break duplicate-GUID registration.
- Integration role: gates the WMI core and pulls in `drivers/platform/wmi/tests/Kconfig`.
- Risks: legacy naming is explicitly a compatibility knob with corner-case failures for duplicated GUIDs.
- Study notes: the naming option matters because `core.c` has special duplicate-GUID handling tied to it.
