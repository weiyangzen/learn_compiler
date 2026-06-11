# Research: sources/bpf-next/drivers/char/ipmi/ipmi_dmi.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_dmi.c`
SMBIOS/DMI decoder that discovers IPMI interfaces from firmware tables and synthesizes platform devices for either SI or SSIF backends, while also caching slave-address metadata for later lookup by ACPI-driven paths. Key logic is in `dmi_decode_ipmi()`, which interprets DMI type 38 fields, handles old-vs-new table formats, works around broken SSIF tables, and translates the result into `struct ipmi_plat_data` for `ipmi_platform_add()`. Study note: this file is effectively firmware glue; it makes conservative assumptions for old tables and prefers resilience over strict validation.
