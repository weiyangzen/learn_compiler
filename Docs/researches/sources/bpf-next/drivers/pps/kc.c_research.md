# Research: sources/bpf-next/drivers/pps/kc.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/kc.c`
Purpose: optional in-kernel PPS consumer binding layer for `hardpps()`. Important symbols: `pps_kc_bind()`, `pps_kc_remove()`, `pps_kc_event()`, and global binding state guarded by `pps_kc_hardpps_lock`. Dependencies/integration: compiled only with `CONFIG_NTP_PPS`, called from PPS core ioctl handling and event delivery. Risks/study notes: supports only one bound source globally; bind/unbind semantics are edge-mask driven and intentionally reject competing sources.
