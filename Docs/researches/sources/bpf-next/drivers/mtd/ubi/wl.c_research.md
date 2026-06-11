# Research: sources/bpf-next/drivers/mtd/ubi/wl.c

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/wl.c`
- Purpose: wear-leveling and scrubbing subsystem. It tracks free/used/scrub/erroneous PEBs, asynchronously erases returned PEBs, moves data from low-EC used blocks to higher-EC free blocks, and schedules scrubbing after bitflips.
- Important symbols/configuration: RB trees `used/free/scrub/erroneous`, protection queue `pq`, worker pipeline (`schedule_erase()`, `erase_worker()`, `wear_leveling_worker()`, `do_work()`), exported APIs `ubi_wl_get_peb()`, `ubi_wl_put_peb()`, `ubi_wl_scrub_peb()`, `ubi_wl_flush()`, `ubi_bitflip_check()`, `ubi_sync_erase()`. Tuning constants: `WL_RESERVED_PEBS`, `UBI_WL_THRESHOLD`, `WL_FREE_MAX_DIFF`, `WL_MAX_FAILURES`.
- Dependencies: low-level erase/EC-header I/O from `io.c`, metadata reads via `ubi_io_read_vid_hdr()`, LEB copying via `ubi_eba_copy_leb()`, reserve accounting in `misc.c`, optional fastmap-specific helpers from `wl.h` / included `fastmap-wl.c`.
- Integration role: this is the allocator/recycler of physical eraseblocks for the rest of UBI. EBA and update code depend on it for free PEB acquisition and safe delayed erase. It also enforces read-only fallback when background failures become unrecoverable.
- Risks: concurrency is the dominant complexity: `wl_lock`, `move_mutex`, `work_sem`, `fm_eba_sem`, and `fm_protect` all interact. The move path has many partial-result branches (`MOVE_*`) and several state-restoration modes (`protect`, `keep`, `scrubbing`, `erroneous`, `erase`). There is a likely logging bug in `out_error`: the `vol_id != -1` and `else` branches appear to print mismatched argument meanings. Non-fastmap `ubi_wl_get_peb()` returns with `fm_eba_sem` held, so callers must respect that contract.
- Study notes: the protection queue is fundamental: newly allocated PEBs are intentionally shielded from immediate WL movement for a number of global erase cycles. Also note the split between normal used blocks and `erroneous` blocks, which suppress repeated failed move attempts.
