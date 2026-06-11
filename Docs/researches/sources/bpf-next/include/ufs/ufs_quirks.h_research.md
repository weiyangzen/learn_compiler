# Research: sources/bpf-next/include/ufs/ufs_quirks.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/ufs/ufs_quirks.h`
Purpose: device-quirk catalog for matching UFS vendor/model pairs to workaround bitmasks. Integration is through `ufs_dev_quirk` tables and `ufshcd_fixup_dev_quirks()`; risk is behavioral complexity, since each bit toggles nontrivial recovery/timing/power-policy logic elsewhere.
