# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/devlink.h

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/devlink.h`
- Purpose: public header for the driver’s devlink integration points.
- Important symbols: setup/teardown entry points for params and regions, param get/set hooks used by DSA devlink plumbing, and `mv88e6xxx_devlink_info_get()` for `devlink info`.
- Integration: this is the narrow interface consumed by the rest of the mv88e6xxx driver; implementation details remain private to `devlink.c`.
- Risks and study notes: no capability macros or stubs here, so callers must arrange that the corresponding devlink features are valid for the current chip.
