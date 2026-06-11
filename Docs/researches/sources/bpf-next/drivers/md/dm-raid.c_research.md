# Research: sources/bpf-next/drivers/md/dm-raid.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-raid.c`
- Purpose: large device-mapper RAID target covering RAID0/1/10/4/5/6 construction, metadata superblock handling, takeover and reshape logic, runtime status/messages, suspend/resume integration, and MD personality orchestration.
- Important symbols/configuration: `struct raid_set` is the core object embedding `mddev`, target flags, reshape/takeover parameters, journal device, and per-device `raid_dev`s. Constructor-option infrastructure is built around `CTR_FLAG_*`, valid-flag masks per RAID level, `raid_types[]`, and parsers such as `parse_raid_params()` / `parse_dev_params()`. On-disk metadata is `struct dm_raid_superblock`, with v1.9.0 extensions gated by `FEATURE_FLAG_SUPPORTS_V190`.
- Dependencies: deep integration with MD (`mddev`, personalities, bitmap, raid1/5/10 code), DM target APIs, block devices, workqueues, and superblock I/O. Many helpers assume MD semantics such as `md_run`, `md_start`, reshape callbacks, recovery flags, and bitmap ops.
- Integration role: this is the DM wrapper that translates table lines and runtime messages into MD array state, persists/loads DM-specific superblocks, validates redundancy, and coordinates reshape/takeover workflows around MD personalities.
- Risks: constructor logic is state-heavy and full of interdependent flags; subtle combinations can change behavior materially. Reshape/takeover paths rely on correct superblock interpretation and careful data-offset handling for out-of-place reshape. Superblock compatibility checking is strict, and old metadata blocks some conversions. Capacity/reshape logic is especially error-prone because it mixes requested geometry, current geometry, and MD runtime geometry.
- Study notes: key study areas are `parse_raid_params()`, `analyse_superblocks()`, `rs_setup_takeover()/rs_setup_reshape()`, and the suspend/preresume/resume flow. The file is effectively a policy/translation layer on top of MD rather than a standalone RAID implementation.
