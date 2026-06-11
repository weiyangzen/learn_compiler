# Research: sources/bpf-next/drivers/mtd/ubi/upd.c

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/upd.c`
- Purpose: implements whole-volume update and atomic logical-eraseblock replacement, using on-flash update markers for crash detection.
- Important symbols/configuration: `set_update_marker()`, `clear_update_marker()`, `ubi_start_update()`, `ubi_more_update_data()`, `ubi_start_leb_change()`, `ubi_more_leb_change_data()`, and helper `write_leb()`. State lives in `vol->upd_*`, `vol->updating`, `vol->changing_leb`, `vol->ch_lnum`, `vol->upd_buf`.
- Dependencies: volume-table persistence through `ubi_change_vtbl_record()`, unmap/write primitives through EBA, flushing through `ubi_wl_flush()`, alignment and trimming through `ubi_calc_data_len()`, userspace copies through `copy_from_user()`.
- Integration role: this is the recovery-safe write/update layer above EBA. It coordinates metadata state (`upd_marker`) with actual remapping/unmapping so attach can detect interrupted updates and block normal I/O.
- Risks: several error paths set `vol->updating = 1` or allocate `upd_buf` before later failures; cleanup is not always visible in the same function, so callers must handle partial-start failures carefully. Dynamic-volume updates intentionally skip trailing `0xFF`, which preserves appendability but means physical content may be shorter than caller-supplied aligned data. `copy_from_user()` returning nonzero is treated as hard `-EFAULT`.
- Study notes: static and dynamic volume writes diverge materially. Static last-LEB writes preserve exact logical length via `ubi_eba_write_leb_st()`, while dynamic writes normalize trailing free space.
