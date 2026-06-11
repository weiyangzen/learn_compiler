# Research: sources/bpf-next/include/linux/phylib_stubs.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phylib_stubs.h`
- Purpose: indirection layer that exposes selected PHYLIB services without hard-linking all users to full PHYLIB implementations.
- Important symbols/config: global `phylib_stubs` table with function pointers for hwtstamp and stats; inline wrappers `phy_hwtstamp_get/set()`, `phy_ethtool_get_phy_stats()`, `phy_ethtool_get_link_ext_stats()`.
- Dependencies/integration: wrappers require `ASSERT_RTNL()` because registration/unregistration of stubs is RTNL-serialized.
- Risks/study notes: runtime `NULL` `phylib_stubs` yields `-EOPNOTSUPP` or no-op behavior even when `CONFIG_PHYLIB` is enabled, so this is a dynamic availability layer, not just compile-time gating.
