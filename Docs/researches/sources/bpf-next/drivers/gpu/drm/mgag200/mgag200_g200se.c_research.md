# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200se.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200se.c`
Purpose: G200SE A/B support with heavy revision-specific branching for limits, PLL programming, and FIFO priority tuning. Important symbols: PCI option init, `unique_rev_id` detection, `mgag200_g200se_set_hiprilvl()`, two PLL algorithms (`_00_` and `_04_`), two update routines, per-revision `mgag200_device_info` tables, and `mgag200_g200se_device_create()`. Dependencies/integration: uses shared mode helpers plus BMC VGA output; chooses `device_info` and `device_funcs` dynamically from MMIO-reported revision and PCI type. Risks/study notes: this is the most branchy mgag200 variant here; `bug_no_startadd` changes framebuffer-base handling for some revisions, and PLL validation can fail if the nearest clock misses the 0.5% tolerance.
