# Research: sources/bpf-next/include/linux/phy/phy-dp.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/phy-dp.h`
- Purpose: defines DisplayPort PHY submodes and configuration payload.
- Important symbols/config: `PHY_SUBMODE_DP`, `PHY_SUBMODE_EDP`, and `struct phy_configure_opts_dp` with `link_rate`, `lanes`, per-lane `voltage[]`/`pre[]`, plus `ssc` and `set_*` bitfields.
- Dependencies/integration: consumed through generic PHY `configure`/`validate` operations when `PHY_MODE_DP` is selected.
- Risks/study notes: the `set_rate`/`set_lanes`/`set_voltages` flags imply partial reconfiguration support; callers must not assume every field is always applied.
