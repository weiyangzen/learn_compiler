# Research: sources/bpf-next/drivers/vdpa/solidrun/snet_hwmon.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/solidrun/snet_hwmon.c`
Purpose: exposes DPU monitor readings via the Linux hwmon subsystem.

Important symbols/configuration: fixed register offsets under `psnet->cfg.hwmon_off` cover temperatures, current, power, and voltage; `snet_howmon_read()` dispatches reads by sensor type/attribute/channel; `snet_hwmon_info` defines exposed channels/labels; `psnet_create_hwmon()` registers the hwmon device.

Dependencies/integration: depends on `psnet_read64()` and `struct psnet` from `snet_vdpa.h`. Called from PF probe when `SNET_CFG_FLAG_HWMON` is advertised and `CONFIG_HWMON` is enabled.

Risks: all attributes are reported read-only; naming has minor typos (`howmon`, `hwmono`) but functionally local; no unit conversion logic is visible, so consumers must trust firmware units.

Study notes: this is PF-only observability and not part of vDPA device semantics.
