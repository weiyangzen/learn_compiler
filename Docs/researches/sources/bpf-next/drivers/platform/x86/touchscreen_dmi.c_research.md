# Research: sources/bpf-next/drivers/platform/x86/touchscreen_dmi.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/touchscreen_dmi.c`
- Purpose/integration: DMI-driven fixup layer for x86 touchscreen devices with bad or incomplete firmware descriptions. `struct ts_dmi_data` carries an ACPI name prefix, property table, and optional `efi_embedded_fw_desc`; `touchscreen_dmi_table[]` maps many specific DMI signatures to those fixups, and `ts_dmi_init()` registers an I2C bus notifier early enough to attach software-node properties before ACPI-enumerated clients probe.
- Key symbols/deps/risks: property tables encode touchscreen geometry/orientation plus vendor flags like `silead,home-button`, pen support, and firmware names; some entries provide only embedded firmware metadata. `ts_parse_props()` also supports a kernel cmdline override via `i2c_touchscreen_props=` and gives cmdline data precedence while copying DMI firmware info if present. Risks are mostly maintenance and matching fragility: the file relies on hand-sorted tables, `ts_dmi_data.embedded_fw` must remain the first member, `strstarts(client->name, ts_data->acpi_name)` is prefix-based, and cmdline parsing only distinguishes bool/u32/string by `=` and leading digit.
