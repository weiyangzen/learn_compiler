# Research: sources/bpf-next/drivers/platform/x86/dell/dell-wmi-descriptor.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-wmi-descriptor.c`
Purpose: shared Dell WMI descriptor validator and metadata provider for other Dell WMI drivers. Important symbols are `descriptor_valid`, the global `wmi_list`, exported getters for descriptor validity/interface version/size/hotfix, and probe-time validation of the 128-byte descriptor block signature `"DELL WMI"`. Dependencies are WMI, ACPI object parsing, and a small in-kernel registry built with `list_head` plus mutex protection. Integration role: dependent drivers call `dell_wmi_get_descriptor_valid()` and `dell_wmi_get_interface_version()` to gate their own probing and parsing behavior. Risks/study notes: getters return the first entry from a global list rather than keying by specific device; invalid descriptors permanently set a negative `descriptor_valid`; signature checking uses `obj->string.pointer` on a buffer object, which works via union layout but is worth noticing when auditing for type cleanliness.
