# Research: sources/bpf-next/drivers/block/aoe/aoeblk.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/aoe/aoeblk.c`
Purpose: block-layer frontend for AoE disks, plus sysfs/debugfs observability.

Important symbols/configuration: module parameter `aoe_maxsectors`; sysfs attrs `state`, `mac`, `netif`, `firmware-version`, `payload`; debugfs show path; block ops `aoeblk_open/release/ioctl/getgeo`; blk-mq queue hook `aoeblk_queue_rq`; deferred disk allocation `aoeblk_gdalloc`.

Dependencies/integration: consumes `aoedev` state, queues requests to `d->rq_list`, kicks `aoecmd_work`, and allocates `gendisk`/tag set/mempool used by the command engine. Exit/init manage debugfs and buffer slab cache.

Risks: request queuing assumes `d->lock` protects both device state and work scheduling; `aoeblk_gdalloc` has multi-stage allocation and retry-on-failure logic driven by flags; sysfs/debugfs assume targets may be absent/partial.

Study notes: disk creation is deferred because `blk_mq_alloc_disk` and `add_disk` may sleep, while discovery/config response handling often cannot.
