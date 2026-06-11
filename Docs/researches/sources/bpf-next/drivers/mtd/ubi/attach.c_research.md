# Research: sources/bpf-next/drivers/mtd/ubi/attach.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/ubi/attach.c`
- Purpose: implements UBI attach-time scanning and reconstruction of on-flash state: volumes, logical eraseblocks, free/erase/corrupt lists, fastmap handling, and final handoff to volume-table, wear-leveling, and EBA initialization.
- Important symbols: `struct ubi_attach_info` is populated through RB trees of `ubi_ainf_volume` and `ubi_ainf_peb`; `find_or_add_av()` and `ubi_add_to_av()` build volume/LEB state; `scan_peb()` is the core state machine for EC/VID header analysis; `ubi_compare_lebs()` resolves duplicate LEB copies by sequence number and data CRC; `late_analysis()` decides whether the medium is empty or too corrupted; `ubi_attach()` orchestrates fastmap/full-scan and downstream init.
- Dependencies: deep UBI core dependencies from `ubi.h` and media I/O helpers: EC/VID read/write, CRC32, RB trees, lists, slab caches, and optional fastmap code behind `CONFIG_MTD_UBI_FASTMAP`.
- Integration role: this is the entry path for attaching an MTD device as a UBI device. Its output is consumed immediately by `ubi_read_volume_table()`, `ubi_wl_init()`, and `ubi_eba_init()`.
- Risks: this file encodes UBI’s most critical recovery heuristics. Corruption classification distinguishes power-cut artifacts from unexpected corruption by reading data contents and ECC behavior; wrong classification can cost capacity or preserve garbage. Sequence-number and copy-flag handling are central to correctness after unclean shutdowns.
- Study notes: read it as three layers: data structures/build helpers, per-PEB scan logic, then attach orchestration. The comments are unusually important because the code’s policy choices are subtle and failure-mode driven.
