# Research: sources/bpf-next/drivers/mtd/mtd_blkdevs.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtd_blkdevs.c`
- Purpose: common block-layer bridge for MTD “translation layers” (`mtd_blktrans_ops`), handling block device creation, blk-mq request dispatch, and MTD add/remove notification.
- Key symbols/config: `register_mtd_blktrans()` allocates a major and registers an MTD notifier; `add_mtd_blktrans_dev()` allocates a tag set/disk, chooses `devnum`, derives disk names, and exposes queue limits for discard/flush; `mtd_blktrans_work()` serializes requests under `dev->lock` and optionally runs translation-layer background work once per idle period.
- Dependencies/integration/risk: depends on `mtdcore`’s notifier and table mutex plus blk-mq/gendisk APIs. Study note: this layer assumes translation ops provide sector semantics (`blkshift`, `blksize`) and manages lifetime with both `kref` and MTD/module references, so teardown ordering is the main thing to understand.
