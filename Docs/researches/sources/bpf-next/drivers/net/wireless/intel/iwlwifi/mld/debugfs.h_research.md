# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/debugfs.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/debugfs.h`
Macro-heavy helper layer that generates debugfs `file_operations` wrappers for root-MLD, vif, link, and link-sta objects while routing reads/writes through `wiphy_locked_debugfs_*()` helpers. It also provides object-to-`iwl_mld` adapters such as `iwl_mld_from_vif()` and `iwl_mld_from_link_sta()`.

Its integration role is boilerplate elimination and lock-context normalization for `debugfs.c`. Study note: the macros hide a lot of control flow and object typing, so debugging open/read/write behavior usually requires expanding these wrappers mentally alongside the concrete handler in `debugfs.c`.
