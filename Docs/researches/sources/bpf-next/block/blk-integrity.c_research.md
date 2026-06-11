# Research: sources/bpf-next/block/blk-integrity.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-integrity.c`
- Purpose: block-layer integrity metadata helpers for protection information (PI/DIF), merge checks, ioctl capability reporting, and integrity sysfs attributes.
- Important symbols/config: `blk_rq_count_integrity_sg()`, `blk_get_meta_cap()`, `blk_rq_integrity_map_user()`, merge checks (`blk_integrity_merge_rq()`, `blk_integrity_merge_bio()`), profile naming `blk_integrity_profile_name()`, sysfs attrs under `integrity/`.
- Dependencies: `blk_integrity` settings in queue limits, bio integrity payload helpers, user ABI for `FS_IOC_GETLBMD_CAP`, queue limits update/commit path, T10 PI tuple layouts.
- Integration role: connects queue integrity capabilities to request assembly, userspace querying, and admin-facing sysfs toggles for read verify / write generate behavior.
- Risks: integrity merge rules depend on flags, app tag, segment counts, and gap checks; sysfs toggles invert stored flags (`NOVERIFY`, `NOGENERATE`), so read/write semantics are easy to misread.
- Study notes: `blk_get_meta_cap()` is the clearest summary of exported integrity capability structure; use it to map kernel flags to user-visible metadata semantics.
