# Research: sources/bpf-next/block/blk-mq-debugfs.h

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-mq-debugfs.h`
- Purpose: debugfs interface declarations and config-gated stubs for blk-mq.
- Important symbols: `struct blk_mq_debugfs_attr`, request-show helpers, registration/unregistration APIs, and `queue_zone_wplugs_show()`.
- Integration role: provides the shared attr contract used by core queue, scheduler, and rq-qos debugfs registration code.
- Config behavior: under `CONFIG_BLK_DEBUG_FS` real functions exist; otherwise everything compiles to inline no-ops. Zoned write-plug display is further gated by `CONFIG_BLK_DEV_ZONED`.
- Risks: callers must tolerate feature disappearance at compile time; attr users must follow the “either `.show` or `.seq_ops`” convention.
- Study notes: this header is mostly about keeping debugfs support optional without scattering `#ifdef`s through callers.
