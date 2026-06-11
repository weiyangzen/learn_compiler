# Research: sources/bpf-next/fs/btrfs/bio.h

Source group: `group-003529-4bbd24fc49cd`
Grouped report: `Docs/researches/groups/group-003529-4bbd24fc49cd_research.md`

## `sources/bpf-next/fs/btrfs/bio.h`
Purpose: declares the Btrfs bio wrapper and the public submission/repair APIs used by the filesystem’s I/O path.

Important symbols/configuration:
- `struct btrfs_bio` is the high-level I/O container. It embeds:
  - common identity/state: `inode`, `file_offset`, `end_io`, `private`, `pending_ios`, `mirror_num`, `status`, flags.
  - read-specific state: `csum`, inline checksum buffer, `saved_iter`.
  - write-specific state: ordered extent pointer, ordered sums, async checksum work/completion, `orig_physical`, `orig_logical`.
  - metadata-read state: `struct btrfs_tree_parent_check`.
  - embedded `struct bio` last, matching bioset allocation expectations.
- `BTRFS_BIO_INLINE_CSUM_SIZE` defines the small inline checksum buffer before heap fallback.
- `REQ_BTRFS_CGROUP_PUNT` is the private op flag used to submit from the owning blkcg context.
- Inline helper `btrfs_bio()` converts `struct bio *` to `struct btrfs_bio *`.
- `btrfs_backref_has_tree_block_info()` is a tiny helper for non-skinny metadata inline backref iteration.

Dependencies and integration:
- Includes block-layer bio/workqueue types and `tree-checker.h` for metadata parent validation state.
- Acts as the ABI between higher Btrfs code building bios and `bio.c` implementing submission/completion.

Risks and study notes:
- The unionized layout means callers must respect which fields are valid for data reads, data writes, or metadata reads; accidental cross-use would be hard to diagnose.
- `inode` is effectively mandatory for most paths; the implementation only tolerates `NULL` in narrowly defined cases.
- The comment that `bio` must be last is an allocation/layout invariant, not just style.
- For code reading, pair this file with `bio.c`; most fields only make sense when traced through the submission and endio paths.
