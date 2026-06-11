# Research: sources/bpf-next/drivers/rapidio/rio-sysfs.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/rio-sysfs.c`
- Purpose: exports RapidIO devices, networks, and mports into sysfs, including human-readable attributes and a binary maintenance-space `config` file.
- Important symbols: `rio_config_attr()` macro generates simple RO attributes for IDs/revisions; `routes_show`, `lprev_show`, `lnext_show`, and `modalias_show` expose topology and switch routing state; `rio_read_config()`/`rio_write_config()` implement aligned config-space access over the `config` bin attribute; `scan_store()` exposes bus-level rescanning.
- Dependencies: reads fields initialized by scan/core code (`rdev->rswitch->route_table`, `rdev->prev`, `mport->host_deviceid`), uses RapidIO config accessors, sysfs attribute groups, and Linux capability checks (`CAP_SYS_ADMIN`) to gate full maintenance-space reads.
- Integration role: `rio_dev_groups`, `rio_bus_groups`, and `rio_mport_groups` are exported for use by the RapidIO bus/class registration path elsewhere in the subsystem.
- Risks: `routes_show()` and `lnext_show()` assume switch backing data is present; `config` writes expose raw maintenance-space mutation to privileged users; read path avoids undefined config space for non-admins because some hardware hangs on such reads.
- Study notes: `rio_dev_is_attr_visible()` is the switch/non-switch split point. The binary `config` attribute is ABI-relevant because it defines byte ordering and alignment behavior userspace tooling will rely on.
