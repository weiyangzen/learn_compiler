# Research: sources/bpf-next/drivers/platform/x86/dell/dell-wmi-sysman/int-attributes.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-wmi-sysman/int-attributes.c`
Purpose: sysfs exposure and validation for integer BIOS attributes. Important symbols are `validate_integer_input()`, which enforces min/max bounds and strips a leading `+` as a BIOS workaround, plus `populate_int_data()` and the generated sysfs attributes for bounds/increment/current value. Dependencies are identical to the other sysman attribute helpers: shared `wmi_priv`, WMI block reads, and sysfs groups. Integration role: provides the integer-flavored leaf directories beneath the firmware-attributes class tree. Risks/study notes: scalar increment is exposed but not enforced in validation; ACPI integers are again copied via union pointer fields rather than `.integer.value`; invalid WMI package shapes fail the current read with `-EIO`.
