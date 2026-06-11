# Research: sources/bpf-next/drivers/crypto/ccp/ccp-debugfs.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-debugfs.c`
Purpose: optional debugfs exposure for CCP device/queue capabilities and counters. Important symbols: `ccp5_debugfs_setup()`, `ccp5_debugfs_destroy()`, `*_info_read`, `*_stats_read/write`, `*_queue_read/write`. Dependencies: debugfs API, `struct ccp_device`/`ccp_cmd_queue`, CCP v5 register offsets. Integration role: publishes device info, per-queue stats, and reset controls when `CONFIG_CRYPTO_DEV_CCP_DEBUGFS` is enabled. Risks/study notes: visible copy/paste bug prints `total_3des_ops` under label `SHA`; output buffers are fixed 512 bytes and formatting is manual; global debugfs root teardown in `ccp5_destroy()` depends on `ccp_present()` semantics.
