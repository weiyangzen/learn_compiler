# Research: sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_util.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_util.c`
- Purpose/integration: reusable WMI transport wrapper for fixed-size NB04 methods, handling ACPI method evaluation, type checking, and buffer copying.
- Key symbols/deps/risks: `__wmi_method_acpi_object_out()` calls `wmidev_evaluate_method()`, `__wmi_method_buffer_out()` enforces `ACPI_TYPE_BUFFER`, and the exported helpers hardcode method payload sizes of `8->80` and `496->80`. Study note: this layer validates transport shape but does not interpret `return_status`/`return_value` fields from the firmware payloads.
