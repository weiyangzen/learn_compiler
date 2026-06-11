# Research: sources/bpf-next/fs/btrfs/delayed-ref.h

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/delayed-ref.h`
- Purpose: declares delayed ref structures, enums, helpers, and reservation APIs for extent backref deferral.
- Important symbols/config: `enum btrfs_delayed_ref_action`, `struct btrfs_delayed_ref_node`, `struct btrfs_delayed_ref_head`, `struct btrfs_delayed_ref_root`, and user-facing helper `struct btrfs_ref`. Inline helpers `btrfs_calc_delayed_ref_bytes()`, `btrfs_calc_delayed_ref_csum_bytes()`, `btrfs_ref_type()`, `btrfs_delayed_ref_owner()`, and `btrfs_delayed_ref_offset()` encode key accounting and key-type selection rules.
- Integration/study notes: the xarray keying rule is explicit here: bytenr is shifted by `sectorsize_bits`, which matters for 32-bit platforms and density. This header is the best place to learn semantic distinctions between `ref_mod`, `total_ref_mod`, `must_insert_reserved`, `processing`, and `tracked`.
