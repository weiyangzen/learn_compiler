# Research: sources/bpf-next/drivers/mtd/ubi/fastmap-wl.c

Source group: `group-002349-47b1f071bb1a`
Grouped report: `Docs/researches/groups/group-002349-47b1f071bb1a_research.md`

## `sources/bpf-next/drivers/mtd/ubi/fastmap-wl.c`
Bridges fastmap with wear leveling. It manages the fastmap user/WL PEB pools, anchor selection, asynchronous fastmap refresh scheduling, and special PEB allocation/return rules required while fastmap is enabled.

Important symbols/config:
- Workqueue hook: `update_fastmap_work_fn`.
- Anchor/pool helpers: `find_anchor_wl_entry`, `return_unused_pool_pebs`, `ubi_wl_get_fm_peb`, `ubi_refill_pools_and_lock`.
- Supply logic: `wait_free_pebs_for_pool`, `left_free_count`, `can_fill_pools`, `produce_free_peb`, `ubi_wl_get_peb`.
- WL-internal pool use: `next_peb_for_wl`, `get_peb_for_wl`, `need_wear_leveling`.
- Fastmap lifecycle helpers: `ubi_ensure_anchor_pebs`, `ubi_wl_put_fm_peb`, `ubi_is_erase_work`, `ubi_fastmap_close`, `may_reserve_for_fm`.

Dependencies/integration:
- Depends on WL tree helpers (`wl_tree_add`, `find_mean_wl_entry`, `find_wl_entry`, `schedule_erase`, `wear_leveling_worker`, `do_work`) defined elsewhere.
- `fastmap.c` calls into this layer for fastmap block allocation and refresh orchestration.
- Uses the fastmap synchronization trio: `fm_protect`, `work_sem`, `fm_eba_sem`.

Risks:
- Pool refilling temporarily returns pool PEBs back to the free tree, rebuilds both pools, and may swap the anchor; this is lock-sensitive.
- `ubi_wl_get_peb()` may force a fastmap update when pools are exhausted, so ordinary PEB allocation can indirectly trigger metadata writes.
- Several paths degrade to `-ENOSPC` if pool/anchor refresh cannot make progress; failure handling must be read alongside `ubi_update_fastmap()`.

Study notes:
- This file is the policy layer that keeps fastmap cheap at runtime by pre-reserving candidate PEBs.
- Distinguish the two pools: `fm_pool` is for ordinary allocations that must stay fastmap-safe; `fm_wl_pool` is for WL/internal work.
