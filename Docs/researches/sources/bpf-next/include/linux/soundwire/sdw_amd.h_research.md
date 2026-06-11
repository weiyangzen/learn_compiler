# Research: sources/bpf-next/include/linux/soundwire/sdw_amd.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/soundwire/sdw_amd.h`
AMD-specific SoundWire controller-facing definitions layered on top of the generic SDW core. It defines AMD power-management quirks (`AMD_SDW_CLK_STOP_MODE`, `AMD_SDW_POWER_OFF_MODE`), ACP revision IDs, per-link platform data (`acp_sdw_pdata`), manager runtime state (`amd_sdw_manager`), ACPI discovery (`sdw_amd_acpi_info`), multi-link context (`sdw_amd_ctx`), and the probe/exit/scan entry points. Integration role is controller-driver glue between ACP hardware resources, ACPI topology, and the generic `sdw_bus`. Study notes: `amd_sdw_manager` embeds `struct sdw_bus`, so controller code likely treats the generic bus as a subobject; power-mode flags matter because one path implies full reset/re-enumeration and loss of in-band wake support.
