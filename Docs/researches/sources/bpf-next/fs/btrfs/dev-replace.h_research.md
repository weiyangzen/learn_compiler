# Research: sources/bpf-next/fs/btrfs/dev-replace.h

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/dev-replace.h`
- Purpose: public API for device-replace lifecycle and coordination with IO paths.
- Important symbols: control/status entry points, `btrfs_finish_block_group_to_copy()`, and bio gating helpers `btrfs_bio_counter_inc_blocked()` / `btrfs_bio_counter_sub()`.
- Integration/study notes: very small header; most semantics live in `dev-replace.c`. The visible contract is that unrelated IO code can participate in replace blocking through the bio counter and ongoing-state predicate.
