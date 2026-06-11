# Research: sources/bpf-next/drivers/md/dm-bio-record.h

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/dm-bio-record.h`
- Purpose: Tiny helper header for recording and restoring mutable `struct bio` state so DM targets can resubmit bios safely.
- Important symbols/configuration: `struct dm_bio_details` snapshots device, flags, iterator, completion state, and optional integrity payload. `dm_bio_record()` captures fields; `dm_bio_restore()` writes them back.
- Dependencies/integration: Intended for DM targets such as multipath-like retry/resubmit paths; conditionally includes integrity payload fields when `CONFIG_BLK_DEV_INTEGRITY` is enabled.
- Risks: Only the listed mutable fields are preserved. If a target mutates or depends on other BIO state across retries, this helper is insufficient by itself.
- Study notes: This file is effectively part of DM retry semantics and is ABI-relevant because it defines what “restore original bio state” means in this subsystem subset.
