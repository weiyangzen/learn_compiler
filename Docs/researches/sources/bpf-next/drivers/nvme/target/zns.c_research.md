# Research: sources/bpf-next/drivers/nvme/target/zns.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvme/target/zns.c`
Purpose: implements NVMe Zoned Namespace target behavior on top of zoned block devices.

Important symbols: `nvmet_bdev_zns_enable()` validates whether a backing block device can expose ZNS; identify handlers fill `nvme_id_ctrl_zns`/`nvme_id_ns_zns`; zone management receive/send paths run through workqueue-backed handlers; `nvmet_bdev_execute_zone_append()` builds and submits a `REQ_OP_ZONE_APPEND` bio; `nvmet_bdev_zns_parse_io_cmd()` installs ZNS-specific executors.

Dependencies/integration: depends heavily on block zoned APIs (`blkdev_report_zones()`, `blkdev_zone_mgmt()`, `bdev_*zone*()`), NVMe target helpers from `nvmet.h`, and async completion via `zbd_wq`. It is the ZNS specialization layer below generic nvmet I/O parsing.

Risks/study notes: many paths complete asynchronously, so request lifetime and SGL ownership matter. Validation is strict about SLBA alignment, zone state filters, and buffer sizing. `select_all` management sometimes emulates all-zone ops with a bitmap + per-zone bios, which is more expensive than native controller support.
