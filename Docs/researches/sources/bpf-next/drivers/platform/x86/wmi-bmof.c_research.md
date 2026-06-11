# Research: sources/bpf-next/drivers/platform/x86/wmi-bmof.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/wmi-bmof.c`
- Purpose/integration: WMI driver for the standard embedded Binary MOF GUID, exposing the firmware-provided BMOF blob as a read-only sysfs binary attribute `bmof`.
- Key symbols/deps/risks: `wmi_bmof_probe()` calls `wmidev_query_block()` into a `struct wmi_buffer`; `bmof_read()` serves bytes via `memory_read_from_buffer()`; `bmof_bin_size()` derives file size from `buffer->length`; `wmi_bmof_remove()` frees `buffer->data`. Study note: the driver mostly delegates to generic WMI infrastructure and is useful as a firmware-introspection aid.
