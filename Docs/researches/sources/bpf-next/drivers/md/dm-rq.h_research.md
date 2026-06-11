# Research: sources/bpf-next/drivers/md/dm-rq.h

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-rq.h`
- Purpose: internal request-based DM declarations shared by core request-path code and sysfs glue.
- Important symbols: `struct dm_rq_clone_bio_info` embeds cloned `bio` plus back-pointers to original bio and `dm_rq_target_io`; comments explain `front_pad` layout dependency in bioset allocation.
- Exposed API: queue lifecycle (`dm_start_queue`, `dm_stop_queue`), blk-mq setup/teardown (`dm_mq_init_request_queue`, `dm_mq_cleanup_mapped_device`), requeue kick helper, reserved-IO getter, and deprecated sysfs attr handlers for `rq_based_seq_io_merge_deadline`.
- Dependencies/integration: pulls in `<linux/bio.h>`, `<linux/kthread.h>`, and `dm-stats.h`; referenced by `dm-rq.c` and `dm-sysfs.c`.
- Risks/study notes: this header is intentionally narrow; the layout contract for embedded cloned bios is ABI-relevant inside DM’s bioset allocation scheme.
