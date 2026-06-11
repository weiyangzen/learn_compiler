# Research: sources/bpf-next/drivers/platform/x86/amd/amd_isp4.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/amd_isp4.c`
- Purpose: platform glue for AMD ISP4 camera systems that lack sufficient ACPI description; it synthesizes software nodes and instantiates the sensor I2C client.
- Key symbols/config: hardcoded support for OV05C10 (`AMDISP_OV05C10_HID`, addr `0x10`); `amd_isp4_nodes[]` builds a 10-node fwnode graph connecting ISP endpoint and sensor endpoint; `struct amdisp_platform_info` describes board info plus swnode set.
- Dependencies/integration: ACPI match data selects `ov05c10_platform_config`; `software_node_register_node_group()` creates fwnodes; an I2C bus notifier watches adapters named `AMDISP_I2C_ADAP_NAME` and calls `i2c_new_client_device()` when the ISP adapter appears.
- Risks/study notes: sensor support is currently single-model and index-sensitive (`src->swnodes[6]` assumed to be the camera node); adapter matching by string name is brittle; locking only protects one client instance, not broader graph lifetime.
