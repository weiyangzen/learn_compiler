# Research: sources/bpf-next/drivers/acpi/device_sysfs.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/device_sysfs.c`
- Builds ACPI device sysfs/uevent surface: modalias generation, common attributes (`hid`, `cid`, `path`, `status`, power state, `eject`, etc.), and recursive exposure of non-device ACPI data subnodes as kobjects.
- Important pieces are `create_pnp_modalias()`, `create_of_modalias()`, `__acpi_device_uevent_modalias()`, `acpi_show_attr()` visibility filtering, `_STR` UTF-16 conversion in `description_show()`, and the `acpi_data_node` kobject type.
- Integration/risk notes: this code feeds userspace autoloading and inspection, depends on companion matching rules from `bus.c`, and is careful to suppress attributes when firmware objects are absent; study the modalias truncation/error paths and the recursive subnode lifetime handling during attach/remove.
