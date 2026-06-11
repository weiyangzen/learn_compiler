# Research: sources/bpf-next/drivers/mtd/ubi/wl.h

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/wl.h`
- Purpose: small internal header selecting fastmap-aware WL helpers versus non-fastmap stubs and declarations.
- Important symbols/configuration: conditional declarations for `update_fastmap_work_fn()`, `find_anchor_wl_entry()`, `get_peb_for_wl()`, `next_peb_for_wl()`, `need_wear_leveling()`, `ubi_fastmap_close()`, `ubi_fastmap_init()`, `may_reserve_for_fm()`. Under `CONFIG_MTD_UBI_FASTMAP`, `ubi_fastmap_init()` increments reserved PEB count based on `fm_size` and `fm_pool_rsv_cnt`.
- Dependencies: tied directly to `wl.c` and fastmap support compiled elsewhere; depends on `struct ubi_device` / `ubi_wl_entry` from `ubi.h`.
- Integration role: isolates build-time feature branching so `wl.c` can call uniform helper names while swapping in fastmap-specific allocation and scheduling policy.
- Risks: behavior differences are significant. With fastmap enabled, free-PEB selection and WL scheduling semantics are materially different from the non-fastmap path in `wl.c`. Any change here changes reservation accounting at init time.
- Study notes: the non-fastmap `may_reserve_for_fm()` stub returns the candidate unchanged, making anchor reservation a no-op unless fastmap support is compiled in.
