# Research: sources/bpf-next/drivers/platform/x86/dell/dell-wmi-sysman/dell-wmi-sysman.h

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-wmi-sysman/dell-wmi-sysman.h`
Purpose: central shared definitions for the Dell sysman module. Important symbols are the GUID constants, the per-attribute-type storage structs, global `struct wmi_sysman_priv`, enum constants for attribute types/property indexes, and the macro generators for sysfs show/store boilerplate. Dependencies span WMI, device model, capabilities, and all sysman compilation units. Integration role: this header defines the module’s shared ABI and its code-generation style for repetitive sysfs attributes. Risks/study notes: several macros rely on `wmi_priv` globals and linear searches by kobject name; generated getters iterate `<= instances_count`, which deserves attention when auditing bounds; many integer ACPI fields are later read through union members in a type-unsafe style.
