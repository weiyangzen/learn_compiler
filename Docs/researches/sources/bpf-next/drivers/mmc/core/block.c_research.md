# Research: sources/bpf-next/drivers/mmc/core/block.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/block.c`
- Purpose: MMC block driver plus RPMB character-device support; implements gendisk lifecycle, raw ioctl paths, request issuing/completion, partition handling, erase/trim/flush, CQE/HSQ recovery, and debug/sysfs hooks.
- Important symbols: `struct mmc_blk_data` is the main per-disk state; `struct mmc_rpmb_data` wraps RPMB char devices; `mmc_blk_mq_issue_rq()` is the main request dispatcher; `__mmc_blk_ioctl_cmd()` handles raw MMC command passthrough; `mmc_blk_probe()`/`mmc_blk_remove()` bind the driver to `struct mmc_card`.
- Dependencies/config: depends on core MMC/card/host APIs, block layer, RPMB framework, runtime PM, debugfs, CQE support, and `CONFIG_COMPAT`/`CONFIG_DEBUG_FS`; build is gated by `CONFIG_MMC_BLOCK`.
- Integration role: this is the main storage-facing layer for MMC/SD cards. It registers block major `MMC_BLOCK_MAJOR`, an RPMB bus/chrdev range, exposes sysfs/debugfs, manages partition switching, and translates block requests into MMC commands.
- Risks/study notes: this file is highly stateful and concurrency-heavy: krefs, open locking, per-request retries, partition cache updates, runtime PM, CQE recovery, and raw userspace ioctls all interact. Good study anchors are `mmc_blk_alloc_req()`, `mmc_blk_mq_issue_rq()`, `mmc_blk_mq_rw_recovery()`, `mmc_route_rpmb_frames()`, and `mmc_blk_ioctl_*()`.
