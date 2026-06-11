# Research: sources/bpf-next/block/Kconfig

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/block/Kconfig`
Top-level Kconfig for the Linux block layer. It gates whether the block subsystem exists at all and exposes feature toggles for integrity, throttling, cgroup controls, zoned devices, debugfs, encryption, schedulers, and related support libraries.

Important symbols/configuration:
- `menuconfig BLOCK` defaults on, selects `FS_IOMAP` and `SBITMAP`.
- Feature toggles include `BLK_DEV_INTEGRITY`, `BLK_DEV_ZONED`, `BLK_DEV_THROTTLING`, `BLK_WBT`, `BLK_SED_OPAL`, `BLK_INLINE_ENCRYPTION`, `BLOCK_LEGACY_AUTOLOAD`, `BLOCK_HOLDER_DEPRECATED`.
- Several hidden/internal bools (`BLK_RQ_ALLOC_TIME`, `BLK_CGROUP_RWSTAT`, `BLK_MQ_STACKING`, `BLK_ICQ`) support internal dependency wiring.
- Includes subordinate configs via `source "block/partitions/Kconfig"` and `source "block/Kconfig.iosched"`.

Dependencies/integration:
- The symbols here directly control object inclusion in `block/Makefile`.
- Multiple entries depend on `BLK_CGROUP`, `DEBUG_FS`, `KEYS`, `NVME_FC`, or select crypto/checksum helpers.

Risks/study notes:
- `BLOCK_LEGACY_AUTOLOAD` and `BLK_DEV_WRITE_MOUNTED` preserve legacy/unsafe behaviors; both matter for compatibility vs hardening.
- Some options are infrastructure-only and not intended for manual selection.
- Useful map when reading `bdev.c`, `bfq-cgroup.c`, and optional block-layer modules.
