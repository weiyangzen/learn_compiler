# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_al7230b.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_al7230b.c`
- Purpose: AL7230B RF backend, again split across ZD1211 vs ZD1211B with separate init tables, finalize routines, channel programming, and a B-specific 6M edge patch.
- Important symbols: `chan_rv`, `std_rv`, `rv_init1/2`, `zd1211*_al7230b_init_hw()`, `zd1211*_al7230b_set_channel()`, `zd1211b_al7230b_patch_6m()`, `zd_rf_init_al7230b()`.
- Dependencies/integration: uses `chip->new_phy_layout` to choose init variants on ZD1211B; installs either generic or custom 6M patch callback into `struct zd_rf`.
- Risks: multiple silicon/layout branches make the init space broad; many values are annotated as vendor-origin tuning deltas, which suggests fragile hardware behavior; only the non-B path enables `patch_cck_gain`.
- Study notes: both channel-set paths do a partial RF/PLL re-sequence instead of only writing channel tables; ZD1211B path finishes via `zd1211b_al7230b_finalize()`.
