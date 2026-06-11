# Research: sources/bpf-next/fs/ntfs/quota.c

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/quota.c`
Purpose: mark NTFS quotas as out-of-date by editing the quota defaults index entry in `$Quota`.

Important symbols:
- `ntfs_mark_quotas_out_of_date()` opens the quota index, looks up `QUOTA_DEFAULTS_ID`, validates `quota_control_entry`, and sets `QUOTA_FLAG_OUT_OF_DATE` when needed.
- Uses volume flag `NVolSetQuotaOutOfDate(vol)` to avoid repeating work.

Dependencies:
- Index APIs from `index.h`, quota on-disk structs/constants from `quota.h`, debug/error helpers, and volume fields `quota_ino` / `quota_q_ino`.

Integration role:
- Administrative metadata maintenance, likely used on mount/remount or when write activity invalidates quota accounting.

Risks:
- Function returns `bool`, so specific failure reasons are collapsed.
- It only marks state dirty via index entry update; surrounding code must ensure eventual flush.

Study notes:
- Read together with quota structure definitions elsewhere; this file only handles the defaults entry path.
