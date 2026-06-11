# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/devlink.h

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/devlink.h`
- Purpose: public header for the devlink subsystem slice of the driver.
- Important symbols/configuration: declarations for PF/SF allocation, devlink registration, parameter registration, PF/VF port lifecycle, region lifecycle, and Tx-topology export/cleanup helpers.
- Dependencies: forwards `struct ice_pf`, `struct ice_sf_priv`, `struct ice_vf`, `struct ice_vsi`, and `struct devlink`; implementation is spread across `devlink.c` and `port.c`.
- Integration role: defines the narrow interface other driver code uses to opt into devlink services without including implementation details.
- Risks: minimal by itself; correctness depends on callers respecting registration/cleanup order and the implicit lock expectations documented in implementations.
- Study notes: useful as a map of the devlink surface area this driver supports.
