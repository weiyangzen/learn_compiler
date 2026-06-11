# Research: sources/bpf-next/include/linux/badblocks.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/badblocks.h`
- Purpose: bad-block tracking API for block/persistent-memory style devices.
- Important symbols: encoding macros `BB_*` pack offset, extent length, and ACK bit into `u64`; `struct badblocks` stores sorted extents in one page; operations `badblocks_check`, `badblocks_set`, `badblocks_clear`, `ack_all_badblocks`, `badblocks_show/store`, init/exit helpers, and `devm_init_badblocks`.
- Dependencies: seqlock, device model, sector types, page-size assumption via `MAX_BADBLOCKS`.
- Integration role: consumers maintain a compact in-memory bad-extent table, expose it through sysfs-like text interfaces, and synchronize concurrent readers/writers via `seqlock_t`.
- Risks: the data structure is bounded to one page and uses packed sector-based arithmetic; callers must respect `shift`, `sector`, and `size` semantics. `devm_exit_badblocks()` warns if the instance is not associated with the device that initialized it.
- Study notes: the macros explain the on-page format better than the struct does. The `unacked_exist` flag is only probabilistic until a read scan confirms none remain.
