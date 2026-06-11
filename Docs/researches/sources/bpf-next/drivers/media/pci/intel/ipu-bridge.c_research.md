# Research: sources/bpf-next/drivers/media/pci/intel/ipu-bridge.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu-bridge.c`
- Purpose: ACPI/software-node bridge that synthesizes camera fwnode graph data for Intel IPU drivers on platforms whose firmware does not describe usable Linux media topology.
- Important symbols/configuration: `ipu_supported_sensors[]` maps ACPI HIDs to allowed link frequencies; DMI quirk table `upside_down_sensor_dmi_ids`; IVSC discovery helpers (`ipu_bridge_get_ivsc_acpi_dev()`, `ipu_bridge_get_ivsc_csi_dev()`, `ipu_bridge_check_ivsc_dev()`); SSDB parsing via `ipu_bridge_parse_ssdb()`; software-node construction helpers; exported entrypoints `ipu_bridge_init()` and `ipu_bridge_instantiate_vcm()`.
- Integration role: discovers supported ACPI sensors, parses SSDB and `_PLD`, creates software-node graph endpoints, optionally inserts IVSC/MEI CSI intermediates, binds those as secondary fwnodes, and can instantiate VCM I2C clients asynchronously from workqueue context.
- Dependencies: ACPI, DMI, software-node/property/fwnode APIs, V4L2 fwnode helpers, MEI/IVSC naming conventions, runtime PM.
- Risks/study notes: this file is policy-heavy. Sensor support is whitelist-based, so unsupported HIDs are intentionally ignored. It also relies on ACPI consumer relationships and software-node lifetime rules; mistakes here show up as graph/probe-order failures rather than simple device-detection errors.
