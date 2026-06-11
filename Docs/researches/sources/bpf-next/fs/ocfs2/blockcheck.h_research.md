# Research: sources/bpf-next/fs/ocfs2/blockcheck.h

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/blockcheck.h`
Declaration header for block integrity support: stats structure, high-level metadata ECC APIs, low-level block/buffer-head APIs, and Hamming encode/fix helpers. Important symbols are `struct ocfs2_blockcheck_stats` and the split between `_meta_ecc*` wrappers and raw `_block_check_*` functions. It is the ABI boundary used by metadata I/O code such as superblock and other on-disk structure readers/writers; main risk is misuse of low-level APIs without respecting the in-place zeroing/endian requirements described in comments. Study notes: the header comments are unusually important because the implementation depends on those calling conventions.
