# Research: sources/bpf-next/include/linux/phy_fixed.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy_fixed.h`
- Purpose: fixed-link PHY registration API.
- Important symbols/config: `struct fixed_phy_status`, `fixed_phy_register()`, `fixed_phy_register_100fd()`, `fixed_phy_change_carrier()`, `fixed_phy_set_link_update()`.
- Dependencies/integration: gives net drivers a PHYLIB-compatible `struct phy_device` for links without real MDIO hardware; gated by `CONFIG_FIXED_PHY`.
- Risks/study notes: stub behavior returns `ERR_PTR(-ENODEV)` when disabled, unlike many no-op stubs elsewhere. `fixed_phy_set_link_update()` indicates support for dynamic carrier simulation over an otherwise fixed setup.
