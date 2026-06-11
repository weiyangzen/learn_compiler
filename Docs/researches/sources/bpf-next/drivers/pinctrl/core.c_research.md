# Research: sources/bpf-next/drivers/pinctrl/core.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/core.c`
Implements the Linux pinctrl core runtime: global registries (`pinctrldev_list`, `pinctrl_list`, `pinctrl_maps`), pin registration, GPIO-range bridging, state creation/lookup/selection, DT/map consumption, controller registration, PM helpers, and debugfs views. Important symbols include `pinctrl_register[_and_init]`, `pinctrl_enable`, `pinctrl_get/put`, `pinctrl_select_state`, `pinctrl_force_sleep/default`, and the generic group helpers; risks center on lock ordering and partial rollback paths in `pinctrl_commit_state()`, deferred probing via missing mappings/controllers, and the fact that pin/group names are effectively API between DT/maps and drivers.
