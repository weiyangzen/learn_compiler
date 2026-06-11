# Research: sources/bpf-next/block/blk-settings.c

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-settings.c`
- Purpose: validation, normalization, stacking, and update logic for `queue_limits` and queue-level device properties.
- Important symbols/configuration: `blk_validate_limits()`, `blk_set_default_limits()`, `queue_limits_commit_update*()`, `blk_stack_limits()`, `queue_limits_stack_bdev()`, `queue_limits_stack_integrity()`, `blk_set_queue_depth()`, `blk_queue_rq_timeout()`. Specialized validators cover zoned devices, integrity metadata, discard/write-zeroes, and atomic writes.
- Dependencies: interacts with blk-mq freeze/unfreeze, rq_qos depth-change notifications, BDI tuning, integrity types (`t10_pi_tuple`, `crc64_pi_tuple`), and queue feature/flag bits.
- Integration role: this file is the policy gate for driver-provided and stacked-device limits before they become visible to I/O path logic or sysfs.
- Risks: many fields are interdependent, and invalid combinations are downgraded or rejected. Atomic writes and integrity handling are especially constraint-heavy. Stacking logic can silently mark a top device misaligned and zero/trim unsupported capabilities.
- Study notes: `blk_validate_limits()` is the main normalization pass; `blk_stack_limits()` is the main composition pass. Most sysfs limit writes in `blk-sysfs.c` eventually flow through these validators.
