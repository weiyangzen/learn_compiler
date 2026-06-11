# Research: sources/bpf-next/drivers/platform/surface/surface3-wmi.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/surface3-wmi.c`
Implements a Surface 3-specific WMI/platform shim that suppresses the default ACPI lid device, queries lid state via WMI GUID `F7CC25EC-D20B-404C-8903-0ED4359C18AE`, and reports it through an `input` switch device. Important pieces are DMI gating, ACPI namespace walks to find the touchscreen SPI child (`"NTRG"` under `"SPI"`), `acpi_initialize_hp_context()` for notifications, and resume-time lid refresh. Integration is ACPI/WMI/input only; risks are the singleton-global design (`s3_wmi`/`s3_wmi_pdev`) and hard reliance on firmware object names and platform enumeration order.
