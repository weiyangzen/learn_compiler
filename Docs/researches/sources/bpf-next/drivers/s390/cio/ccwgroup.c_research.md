# Research: sources/bpf-next/drivers/s390/cio/ccwgroup.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/cio/ccwgroup.c`
- Purpose: bus driver for grouping multiple ccw devices into one logical group device, with online/offline and ungroup lifecycle.
- Important symbols/config: `ccwgroup_set_online()` / `ccwgroup_set_offline()`, sysfs attributes `online` and `ungroup`, `ccwgroup_create_dev()` for parsing comma-separated slave bus IDs and registering the group, and notifier/workqueue-based teardown on driver unbind.
- Dependencies/integration/risks/study notes: depends on the ccw bus, sysfs links, device core, and a matching `struct ccwgroup_driver`; grouping requires slave devices to share the same underlying ccw driver and `driver_info`. Risks are concurrency around `onoff` and delayed ungroup, plus the visible parser only storing `ssid`/`devno` from bus IDs even though it parses cssid.
