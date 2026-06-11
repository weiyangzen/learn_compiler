# Research: sources/bpf-next/drivers/platform/wmi/internal.h

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/internal.h`
- Purpose: internal header exposing only marshalling helpers used across WMI core/tests.
- Important symbols: `wmi_unmarshal_acpi_object()` and `wmi_marshal_string()`.
- Integration role: keeps cross-file helper declarations out of public kernel WMI headers.
- Risks: minimal; it assumes consumers know `union acpi_object` and `struct wmi_buffer` layouts from external headers.
- Study notes: this file marks the boundary between public WMI API and internal payload-conversion code.
