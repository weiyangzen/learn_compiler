# Research: sources/bpf-next/include/linux/blk_types.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blk_types.h`
Purpose: foundational block-layer types: `block_device`, `bio`, block status codes, request op/flag encoding, and operation classification helpers.

Important symbols/configuration: sector constants (`SECTOR_SHIFT`, `SECTOR_SIZE`), `struct block_device` with per-device state/flags, `blk_status_t` and enumerated `BLK_STS_*` values, `blk_path_error()` retry classification, `blk_opf_t` encoding, `struct bio` layout, bio flag enum, request opcode enum (`REQ_OP_*`), request flag bits (`REQ_*`), and helpers such as `bio_op()`, `op_is_write/flush/sync/discard/zone_mgmt()`, `op_stat_group()`.

Dependencies: `types.h`, `bvec.h`, `device.h`, `ktime.h`, `rw_hint.h`; forward declarations for bio-related and cgroup types.

Integration role: shared base definitions consumed by `blkdev.h`, `blk-mq.h`, crypto, tracing, and almost all block drivers/filesystems.

Risks: `blk_opf_t` packs op in low 8 bits and flags in upper 24; direct bit-twiddling must respect that encoding. `op_is_sync()` semantics include all reads and flush/FUA, not just explicit `REQ_SYNC`. `bio` contains config-dependent members for cgroup, crypto, and integrity, so layout varies by build.

Study notes: this is the semantic vocabulary of the block layer. Understanding `bio` and `blk_status_t` here makes the rest of the block headers much easier to read.
