# Research: sources/bpf-next/drivers/w1/w1_int.c

Source group: `group-003511-821960f945a0`
Grouped report: `Docs/researches/groups/group-003511-821960f945a0_research.md`

## `sources/bpf-next/drivers/w1/w1_int.c`
Purpose: master-device allocation/registration/removal and background-thread startup glue. Important symbols are module params `search_count` and `enable_pullup`, `w1_alloc_dev()`, `w1_add_master_device()`, and `__w1_remove_master_device()` which stops the worker thread, detaches slaves, processes pending async callbacks, and emits netlink removal. Dependencies are core globals from `w1_internal.h`, kthreads, master sysfs creation, and netlink. Integration role: entry/exit path used by physical master drivers like GPIO/UART. Risk/study note: removal waits on master `refcnt` and services async callbacks while waiting, so callback code must be robust during teardown.
