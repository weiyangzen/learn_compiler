# Research: sources/bpf-next/fs/xfs/scrub/rcbag.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/rcbag.h`
- Purpose: public interface for the refcount-bag utility.
- Important symbols: lifecycle (`rcbag_init`, `rcbag_free`), mutation (`rcbag_add`, `rcbag_remove_ending_at`), query (`rcbag_count`, `rcbag_next_edge`), and debug (`rcbag_dump`).
- Dependencies/integration: intentionally opaque `struct rcbag`; callers only see XFS transaction and rmap-facing APIs.
- Risks/study notes: interface implies transactional use; most mutators require a live `struct xfs_trans *`.
