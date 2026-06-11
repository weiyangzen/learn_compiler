# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_drvinfo.c

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_drvinfo.c`
- Purpose: exposes temperature information via `hwmon` when the kernel has HWMON support.
- Important symbols: `aq_hwmon_read`, `aq_hwmon_read_string`, `aq_hwmon_is_visible`, `aq_drvinfo_init`; channels are `"PHY Temperature"` and `"MAC Temperature"`.
- Dependencies/integration: depends on `aq_nic_s`, `aq_fw_ops`, and `aq_hw_ops`; prefers firmware callbacks for temperatures, with MAC temperature falling back to a hardware op. `aq_drvinfo_init()` is the visible entry point.
- Risks/study notes: channel visibility is runtime-capability-driven; if neither FW nor HW callback exists, the channel disappears rather than returning a synthetic value.
