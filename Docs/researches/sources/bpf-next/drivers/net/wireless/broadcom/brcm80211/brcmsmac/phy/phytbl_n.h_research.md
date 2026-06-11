# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.h

Source group: `group-002791-6290cff473b0`
Grouped report: `Docs/researches/groups/group-002791-6290cff473b0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.h`
- Purpose: declaration header for the MIMO/N-PHY table bundles defined in `phytbl_n.c`.
- Important symbols: `ANT_SWCTRL_TBL_REV3_IDX`, externs for all `mimophytbl_info_rev*` descriptor arrays and their size constants, plus exported `noise_var_tbl_rev3` and `noise_var_tbl_rev7`.
- Dependencies: includes `<types.h>` and `phy_int.h`.
- Integration role: provides the named entry points for revision-specific PHY table loading logic elsewhere in the driver.
- Risks: no include guard is visible. Because the public surface is large and revisioned, any missing or inconsistent extern would become a link-time or runtime selection issue.
- Study notes: the naming scheme is systematic: `rev0`, `rev3`, `rev7`, `rev16`, with `volatile` variants for tables that are likely rewritten more dynamically.
