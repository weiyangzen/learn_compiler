# Research: sources/bpf-next/drivers/s390/block/dasd_genhd.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_genhd.c`
- Purpose: owns DASD `gendisk` lifecycle, block major registration, disk naming, and partition scan/teardown.
- Important symbols/config: module params `queue_depth` and `nr_hw_queues`; `dasd_name_format`; `dasd_gendisk_alloc/free`; `dasd_scan_partitions`; `dasd_destroy_partitions`; static major `DASD_MAJOR`.
- Dependencies/integration: binds `struct dasd_block` to blk-mq via `dasd_mq_ops`, `blk_mq_alloc_tag_set`, `blk_mq_alloc_disk`; attaches `dasd_device_operations`; links `gendisk` back to `dasd_device` with `dasd_add_link_to_gendisk`.
- Risks/study notes: device index is capped by `DASD_PER_MAJOR`; partition scan intentionally keeps `bdev_file` open until `dasd_destroy_partitions`, so offline handling depends on that paired lifecycle; disk naming fails hard on buffer exhaustion.
