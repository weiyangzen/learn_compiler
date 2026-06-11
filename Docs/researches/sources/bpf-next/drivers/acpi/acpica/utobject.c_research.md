# Research: sources/bpf-next/drivers/acpi/acpica/utobject.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utobject.c`
Purpose: creates ACPICA internal operand objects, manages descriptor allocation/free, and computes externalized object sizes for API return buffers.

Important symbols/configuration: constructors `acpi_ut_create_internal_object_dbg`, `acpi_ut_create_package_object`, `acpi_ut_create_integer_object`, `acpi_ut_create_buffer_object`, `acpi_ut_create_string_object`; validation/allocation routines `acpi_ut_valid_internal_object`, `acpi_ut_allocate_object_desc_dbg`, `acpi_ut_delete_object_desc`; sizing helpers `acpi_ut_get_simple_object_size`, `acpi_ut_get_package_object_size`, `acpi_ut_get_object_size`.

Dependencies/integration: depends on operand cache `acpi_gbl_operand_cache`, object reference management, package walking via `acpi_ut_walk_package_tree`, pathname sizing via `acpi_ns_get_pathname_length`, and Linux `kmemleak_not_leak`. This is central to ACPICA object lifetime and external object marshaling.

Risks: only a subset of operand/reference types can be converted to external objects; unsupported types return `AE_TYPE`. Region/buffer-field/bank-field objects require a linked secondary `ACPI_TYPE_LOCAL_EXTRA` descriptor, so partial allocation failure handling matters. Size calculations depend on precise alignment rules.

Study notes: the object-size path is a key bridge between interpreter internals and exported `union acpi_object` buffers. Package sizing is recursive but implemented through `ut_walk_package_tree` callbacks rather than recursion.
