# Research: sources/bpf-next/drivers/soundwire/sysfs_slave.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/sysfs_slave.c`
- Purpose: sysfs implementation for SoundWire slave devices and their advertised DisCo properties.
- Important symbols/config:
  - Root attributes include `modalias`; `dev-properties` exports core slave capability fields.
  - `dp0` group is conditionally visible when `slave->prop.dp0_prop` exists.
  - Status group exposes human-readable attachment state and device number, with `"UNATTACHED"`/`"RESERVED"` intentionally capitalized.
  - Exported group arrays: `sdw_attr_groups[]` and `sdw_slave_status_attr_groups[]`.
- Dependencies/integration:
  - Consumed by `slave.c` during device registration.
  - Reads directly from `slave->prop` populated by firmware parsing and runtime enumeration.
- Risks:
  - Sysfs output assumes property pointers and counts remain valid for device lifetime.
  - Device number shows `"N/A"` only for `UNATTACHED`; other anomalous states still print numeric values.
- Study notes: good reference for which parsed slave properties are considered user-visible/stable enough to expose through sysfs.
