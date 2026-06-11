# Research: sources/bpf-next/drivers/ufs/core/ufs-sysfs.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-sysfs.c`
- Purpose: very broad sysfs surface for UFS controller/device state, power policy, descriptors, flags, attributes, write booster controls, monitoring counters, HID defrag controls, and per-LUN descriptor access.
- Important symbols: `ufs_sysfs_add_nodes()/remove_nodes()` create/remove grouped attributes; `ufshcd_us_to_ahit()` exports auto-hibern8 encoding; helper macros `UFS_DESC_PARAM`, `UFS_STRING_DESCRIPTOR`, `UFS_FLAG`, `UFS_ATTRIBUTE`, `UFS_UNIT_DESC_PARAM` generate many readonly descriptor/flag/attribute files; `ufs_sysfs_groups[]` is the top-level group registry.
- Dependencies: heavy use of `host_sem`, runtime PM, `ufshcd_query_*` / `ufshcd_read_desc_param()`, HCI register reads, device info fields, block queue freeze for `max_number_of_rtt_store()`, and standard sysfs/device attribute APIs.
- Integration role: primary admin/inspection ABI for the UFS core. It exposes both controller-local settings (`rpm_lvl`, `auto_hibern8`, PM QoS) and device-query backed properties (descriptors, flags, attributes, HID).
- Risks: large ABI surface with many mutable knobs; most handlers assume `hba->ufs_device_wlun`-backed PM and access gating; several writes have side effects on live hardware (`wb_on`, `auto_hibern8`, HID triggers, `max_number_of_rtt`); descriptor access paths cap param reads to 8 bytes; some stores silently ignore changes in certain states, e.g. monitor chunk size only when disabled.
