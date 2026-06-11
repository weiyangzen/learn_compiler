# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_ddp.c

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_ddp.c`
- Purpose: Dynamic Device Personalization profile management, driven through ethtool flash. It validates package headers, checks whether a profile already exists or overlaps, writes/removes profile data, and tracks rollback-able loads.
- Important symbols: `i40e_ddp_flash`, `i40e_ddp_load`, `i40e_ddp_restore`; profile-list helpers (`i40e_ddp_does_profile_exist`, `i40e_ddp_does_profile_overlap`, `i40e_ddp_profiles_eq/overlap`); firmware bookkeeping helpers (`i40e_add_pinfo`, `i40e_del_pinfo`).
- Dependencies/integration: uses kernel firmware loading (`request_firmware`), adminq DDP operations (`i40e_aq_get_ddp_list`, `i40e_aq_write_ddp`, `i40e_write_profile`, `i40e_rollback_profile`), and package-layout helpers/types from the broader driver.
- Risks/study notes: package validation is intentionally basic: version, total size, segment alignment, and segment offsets, but not segment overlap/content semantics. If profile write succeeds and `i40e_add_pinfo` fails, the code returns error without rolling back the just-written profile. The “old profile” list actually stores the newly loaded package so it can be removed later; it is rollback of the last add, not restoration of a previous unrelated device state.
