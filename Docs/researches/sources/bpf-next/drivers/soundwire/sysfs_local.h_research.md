# Research: sources/bpf-next/drivers/soundwire/sysfs_local.h

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/sysfs_local.h`
- Purpose: internal sysfs declarations shared by SoundWire device/sysfs code.
- Important symbols/config:
  - Externs for `sdw_slave_status_attr_groups` and `sdw_attr_groups`.
  - Declares `sdw_slave_sysfs_dpn_init()`.
- Dependencies/integration:
  - Included by slave/sysfs code and any device-registration path that needs these attribute groups.
- Risks:
  - No logic here; issues would be mismatched declarations/definitions.
- Study notes: purely an internal header.
