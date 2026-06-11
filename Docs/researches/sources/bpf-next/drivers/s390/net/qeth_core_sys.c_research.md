# Research: sources/bpf-next/drivers/s390/net/qeth_core_sys.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_core_sys.c`
- Purpose: implements common `qeth` sysfs device attributes and groups for card state, port/queue/buffer settings, recovery triggers, isolation, switch attributes, hw trap control, and batching (`blkt`) timers.
- Important symbols/configuration: `DEVICE_ATTR(...)` instances feed `qeth_dev_group`, `qeth_dev_extended_group`, and `qeth_dev_blkt_group`; helpers like `qeth_dev_blkt_store()`, `qeth_get_bufsize_str()`, and store paths enforce value parsing and policy.
- Dependencies: tightly coupled to `struct qeth_card`, `card->qdio`, `card->options`, `card->info`, `card->dev`, and many core helpers/macros from `qeth_core.h` such as `IS_IQD`, `IS_LAYER3`, `qeth_schedule_recovery()`, `qeth_setup_discipline()`, and `qeth_setadpparms_set_access_ctrl()`.
- Integration role: exposes runtime and offline configuration knobs to user space; some writes only update cached software state, others synchronously program hardware if reachable.
- Risks: many stores require `CARD_STATE_DOWN`; lock discipline varies (`conf_mutex` vs `discipline_mutex`), so behavior depends on caller path; `performance_stats` zeroes per-queue/card stats without extra queue-local locking; `layer2` replaces the netdevice object mid-configuration, so lifetime assumptions matter.
- Study notes: the file is the common sysfs surface shared by both layer-2 and layer-3 disciplines, while discipline-specific groups are added elsewhere.
