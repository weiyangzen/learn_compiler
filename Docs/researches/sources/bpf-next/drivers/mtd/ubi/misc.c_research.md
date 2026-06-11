# Research: sources/bpf-next/drivers/mtd/ubi/misc.c

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/misc.c`
- Purpose: small shared helpers for buffer inspection, static-volume verification, reserve accounting, and log formatting.
- Important symbols/configuration: `ubi_calc_data_len()` trims trailing `0xFF` and re-aligns to `min_io_size`; `ubi_check_volume()` fully reads static volumes and CRC-checks each LEB via EBA; `ubi_update_reserved()` / `ubi_calculate_reserved()` maintain bad-block reserve pools; `ubi_check_pattern()` is the generic byte-pattern validator.
- Dependencies: `ubi_check_volume()` depends on `ubi_eba_read_leb()` and `mtd_is_eccerr()`. Logging helpers depend on `pr_notice/pr_warn/pr_err` and embed `ubi->ubi_num`.
- Integration role: `upd.c` uses `ubi_calc_data_len()` to avoid writing trailing `0xFF` for dynamic volumes; WL and volume-management code use reserve accounting; most files use `ubi_msg()/ubi_warn()/ubi_err()`.
- Risks: `ubi_check_volume()` allocates a full `usable_leb_size` buffer and does linear scanning, so first open of large static volumes is intentionally expensive. Reserve calculations assume caller holds `volumes_lock`; misuse elsewhere would skew accounting.
- Study notes: the log helpers include `__builtin_return_address(0)` in warnings/errors, so call-site identity is part of normal diagnostics.
