# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/acpi_thermal_rel.h

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/acpi_thermal_rel.h`
- Purpose: ABI header for ACPI thermal relationship data and ioctl numbers shared by kernel/user consumers.
- Key symbols/config: ioctl definitions `ACPI_THERMAL_GET_*`; packed kernel structs `art`, `trt`, `psvt`; userspace-facing unions `art_object`, `trt_object`, `psvt_object`.
- Dependencies/integration: assumes ACPI handle types and userspace ioctl layout stability; also exposes parser/misc-device function prototypes under `__KERNEL__`.
- Risks/study notes: packed structs and unions are ABI-sensitive; `psvt` uses a reserved field to carry `control_knob_type`, which is practical but non-obvious.
