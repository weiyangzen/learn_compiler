# Research: sources/bpf-next/drivers/iio/industrialio-acpi.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/industrialio-acpi.c`
Purpose: generic IIO ACPI helpers, mainly mount-matrix parsing and a backward-compatibility helper for ACPI-derived device names/data. `iio_read_acpi_mount_matrix()` evaluates a firmware method like `ROTM`, expects a 3-string package with integer triplets, validates each element is `-1/0/1`, and stores string pointers in `orientation->rotation`; `iio_get_acpi_device_name_and_data()` wraps ACPI match lookup. Dependencies are ACPI core APIs and IIO mount-matrix structs; integration role is used by sensor drivers such as LSM6DSx to consume firmware orientation data. Risks/study notes: the matrix parser is strict about package format, silently returns `false` for missing methods, and is tied to Microsoft’s non-standard ACPI sensor extension format rather than generic ACPI spec behavior.
