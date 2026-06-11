# Research: sources/bpf-next/include/acpi/actypes.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/actypes.h`
- Purpose: core ACPICA type system and portability layer, defining integer types, ACPI-wide typedefs, object model structs, pointer helpers, allocation macros, event/address-space constants, and numerous cross-subsystem enums.
- Important symbols: machine-width-dependent typedefs (`acpi_size`, `acpi_physical_address`, `acpi_native_int`), allocation wrappers (`ACPI_ALLOCATE`, `ACPI_FREE`), pointer arithmetic macros (`ACPI_ADD_PTR`, `ACPI_OFFSET`), object model (`union acpi_object`, `struct acpi_buffer`, `struct acpi_device_info`), and namespace/event/type constants (`ACPI_TYPE_*`, `ACPI_NOTIFY_*`, `ACPI_ADR_SPACE_*`).
- Dependencies/integration: assumes `ACPI_MACHINE_WIDTH` and compiler-dependent 64-bit types come from environment headers; many macros are overridden by OS/compiler headers. This file is effectively the shared contract all ACPICA headers and consumers depend on.
- Risks/study notes: a lot of behavior is compile-time-configurable, so the same source can mean different concrete types/macros on kernel vs userspace builds. The pointer-cast and packed-name helpers are performance-oriented and depend on alignment/host definitions; reviewers should verify which overrides are active from `platform/acenv*.h`.
