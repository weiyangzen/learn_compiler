# Research: sources/bpf-next/block/t10-pi.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/t10-pi.c`
Block-layer integrity engine for T10 PI and extended CRC64 PI: it walks bio data and integrity payloads in lockstep, computes guard tags, verifies or generates tuples, and remaps reference tags when requests are prepared/completed against device LBAs. Important symbols are `struct blk_integrity_iter`, `blk_integrity_interval()`, `bio_integrity_generate()`, `bio_integrity_verify()`, and the remap helpers; dependencies are `blk-integrity`, CRC/IP checksum helpers, bio/bvec iterators, and metadata layout from `struct blk_integrity`; risks are scattered handling of split tuples across segments, csum-type-specific endian rules, and subtle `pi_offset`/`BIP_MAPPED_INTEGRITY` behavior; study the iterator lifecycle and tuple remap helpers together.
