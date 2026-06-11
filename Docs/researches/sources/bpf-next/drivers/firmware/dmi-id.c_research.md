# Research: sources/bpf-next/drivers/firmware/dmi-id.c

Source group: `group-001294-dfd324843c2f`
Grouped report: `Docs/researches/groups/group-001294-dfd324843c2f_research.md`

## `sources/bpf-next/drivers/firmware/dmi-id.c`
- Purpose: Exports selected SMBIOS/DMI identity fields to userspace via a `dmi` class device and sysfs attributes, plus a synthesized `modalias`.
- Important symbols:
  - `struct dmi_device_attribute` extends `device_attribute` with a DMI field id; `sys_dmi_field_show()` formats `dmi_get_system_info(field)` as a line.
  - `ascii_filter()` and `get_modalias()` build the `dmi:` modalias string from selected fields; comments note field append order is ABI-sensitive for `udev hwdb` matching.
  - `dmi_dev_uevent()` injects `MODALIAS=` into uevents using the same serialized form.
  - `dmi_id_init_attr_table()` populates the attribute group dynamically based on which DMI strings exist on the current machine.
- Dependencies/configuration:
  - Relies on `dmi_available`, `dmi_get_system_info()`, the driver core (`class_register`, `device_register`), and kernel init ordering via `arch_initcall(dmi_id_init)`.
  - Sensitive fields such as serials and UUIDs are exported with mode `0400`; others are `0444`.
- Integration role: This is the lightweight, compatibility-oriented sysfs identity surface commonly consumed by userspace rules, inventory tooling, and hardware matching logic.
- Risks / edge cases:
  - `sys_dmi_field_show()` assumes `dmi_get_system_info()` returns a valid string for registered attrs; the dynamic attr-table construction is what makes that safe.
  - `get_modalias()` truncates silently when memory allocation fails or buffer space runs out; the code prioritizes bounded output over completeness.
  - Field order in `fields[]` is effectively ABI and must only grow by appending.
- Study notes:
  - The exported device is `/sys/class/dmi/id` rather than under `/sys/firmware`; this file is about concise string attributes, not raw table exposure.
  - The strange `page[len-1] = '\n';` after `scnprintf("%s\n", ...)` is effectively redundant unless defensive normalization is intended.
