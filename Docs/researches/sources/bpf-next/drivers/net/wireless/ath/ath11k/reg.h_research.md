# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/reg.h

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/reg.h`
- Purpose: regulatory public header with DFS-region enum, PHY capability flags, and exported helpers.
- Important symbols: `enum ath11k_dfs_region`, `ATH11K_REG_PHY_BITMAP_NO11AX`, and APIs such as `ath11k_reg_build_regd()`, `ath11k_reg_handle_chan_list()`, `ath11k_reg_set_cc()`.
- Dependencies: Linux regulatory headers plus forward declarations for ath11k base/radio structures.
- Integration role: interface between WMI/event handling, MAC registration, and regulatory update work.
- Risks/study notes: header is thin; the key conceptual split is between building/storing regdomains and pushing active channel lists/country codes back to firmware.
