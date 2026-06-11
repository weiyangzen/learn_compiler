# Research: sources/bpf-next/drivers/nvdimm/btt.h

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/btt.h`
- Defines the BTT on-media format and in-memory control structures shared by the implementation: map entry bit layout, log group layout, arena superblock, freelist entries, and top-level `arena_info` / `btt`.
- Important ABI-relevant symbols are `MAP_TRIM_SHIFT`, `MAP_ERR_SHIFT`, `MAP_ENT_NORMAL`, `LOG_SEQ_INIT`, `ARENA_{MIN,MAX}_SIZE`, `struct log_entry`, `struct log_group`, and `struct btt_sb`; these control persistent metadata interpretation and must stay layout-stable. The header also defines flag helpers like `ent_lba()`, `ent_e_flag()`, and `nd_inc_seq()`.
- Integration is broad because both device-management and I/O code use these types. Study notes: `struct btt_sb` is explicitly 4 KiB-like metadata with checksum tail semantics, the “normal” map state is encoded by both flag bits set, and comments document the old `(0,2)` vs new `(0,1)` valid-log-slot schemes that `btt.c` must autodetect.
