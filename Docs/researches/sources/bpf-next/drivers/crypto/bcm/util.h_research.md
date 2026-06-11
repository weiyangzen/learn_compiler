# Research: sources/bpf-next/drivers/crypto/bcm/util.h

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/bcm/util.h`
- Purpose: public utility header for Broadcom SPU support functions plus debug logging macros.
- Important symbols/configuration: `flow_log`, `flow_dump`, `packet_log`, `packet_dump`, and `dump_sg` compile to printk/hex-dump code under `DEBUG` and to no-ops otherwise; exports scatterlist, hashing, debugfs, algorithm-name, and CCM-format helpers.
- Risks/study notes: debug macros may call `msleep()` when `debug_logging_sleep` is set, so enabling them changes execution behavior and would be unsafe to rely on in timing-sensitive/atomic contexts.
