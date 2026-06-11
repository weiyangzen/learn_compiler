# Research: sources/bpf-next/drivers/ufs/core/ufshcd-priv.h

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufshcd-priv.h`
- Purpose: private core header aggregating internal helpers, feature hooks, wrapper vops, PM helpers, queue primitives, and optional subsystem declarations for the UFS core.
- Important symbols: `ufshcd_is_user_access_allowed()`, `ufshcd_wb_get_query_index()`, many `ufshcd_vops_*` wrappers, runtime PM helpers (`ufshcd_rpm_get_sync()` etc.), MCQ queue helpers (`ufshcd_inc_sq_tail()`, `ufshcd_mcq_cur_cqe()`), `ufs_is_valid_unit_desc_lun()`, and optional RPMB/hwmon declarations.
- Dependencies: `struct ufs_hba` layout from `<ufs/ufshcd.h>`, PM runtime, variant-op callbacks, and many core types referenced by other files in this manifest.
- Integration role: the internal contract tying together `ufs-sysfs`, `ufs-debugfs`, `ufs-mcq`, `ufs-txeq`, crypto, hwmon, BSG, and RPMB. Most cross-file coupling in this subset is visible through this header.
- Risks: many wrappers return `-ENOTSUPP` or no-op defaults, so callers must distinguish optional from required behavior; helper inlines assume `hba->ufs_device_wlun` exists for PM paths; queue/tag helpers are hot-path and encode layout assumptions such as CQE/SQE sizing and shared tag-set usage.
