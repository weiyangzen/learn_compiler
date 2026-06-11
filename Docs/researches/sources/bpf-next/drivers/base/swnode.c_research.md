# Research: sources/bpf-next/drivers/base/swnode.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/swnode.c`
- Purpose: software-node backend for the firmware-node (`fwnode`) abstraction, including property storage, hierarchy, graph endpoints, and device attachment.
- Important symbols/config: `struct swnode`, `software_node_ops`, `property_entries_dup()/free()`, `software_node_register()/unregister()`, `fwnode_create_software_node()`, `device_add_software_node()`, `device_create_managed_software_node()`, `software_node_notify()`.
- Dependencies: kobject/kset lifetime management, `ida` for child IDs, property entry schema from `<linux/property.h>`, fwnode graph/reference APIs, sysfs links.
- Integration role: lets drivers/platform code synthesize firmware-style nodes and properties at runtime, so generic property and graph consumers work without DT/ACPI backing.
- Risks/study notes: node lookup is linear over the global kset list; property duplication is deep and type-sensitive, especially for string/ref properties; `software_node_notify()` takes an extra kobject ref before creating links and visible failure paths do not obviously drop it, so link-creation errors are worth scrutiny; `device_create_managed_software_node()` does not guard against an existing software node the way `device_add_software_node()` does.
