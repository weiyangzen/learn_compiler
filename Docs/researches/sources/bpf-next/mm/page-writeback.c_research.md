# Research: sources/bpf-next/mm/page-writeback.c

Source group: `group-004012-ef20525cfc25`
Grouped report: `Docs/researches/groups/group-004012-ef20525cfc25_research.md`

## `sources/bpf-next/mm/page-writeback.c`
Purpose: dirty-page throttling and writeback control plane. It computes global/per-wb dirty limits, throttles dirtiers, tracks write bandwidth, and provides common folio writeback helpers.

Important symbols/configuration:
- Sysctl-backed knobs: `dirty_background_ratio`, `dirty_background_bytes`, `vm_dirty_ratio`, `vm_dirty_bytes`, `dirty_writeback_interval`, `dirty_expire_interval`, `vm_highmem_is_dirtyable`.
- Global domain state: `global_wb_domain`, `ratelimit_pages`, `writeback_set_ratelimit()`.
- Dirty throttling machinery:
  - availability/limit calculators: `global_dirtyable_memory()`, `domain_dirty_limits()`, `wb_calc_thresh()`, `cgwb_calc_thresh()`.
  - control model: `wb_position_ratio()`, `wb_update_dirty_ratelimit()`, `balance_dirty_pages()`.
  - per-call entrypoints: `balance_dirty_pages_ratelimited_flags()` and `balance_dirty_pages_ratelimited()`.
- Bandwidth tracking: `wb_domain_writeout_add()`, `wb_update_write_bandwidth()`, `__wb_update_bandwidth()`, `writeout_period()`.
- Folio helpers: `writeback_iter()`, `do_writepages()`, `filemap_dirty_folio()`, `folio_clear_dirty_for_io()`, `__folio_start_writeback()`, `__folio_end_writeback()`.

Dependencies/integration role:
- Integrates VM dirty accounting, backing-dev writeback (`bdi_writeback`/`wb_domain`), memcg writeback domains (`CONFIG_CGROUP_WRITEBACK`), CPU hotplug, tracepoints, and pagecache xarray tags.
- Filesystems use the folio helpers to mark data dirty, iterate writeback candidates, and account writeback completion.
- Throttling blends global state with per-wb and optional per-memcg constraints, so both storage speed and cgroup isolation affect dirtying pace.

Risks:
- The throttling math is nontrivial and intentionally feedback-based; small mistakes in `pos_ratio`, setpoints, or bandwidth estimation would create oscillation or stalls.
- Strict-limit BDIs (`BDI_CAP_STRICTLIMIT`) take a materially different path and rely on per-wb counters even when global dirty state is below freerun.
- Dirty accounting uses both folio flags and xarray tags with deliberate temporary incoherence during writeback preparation; callers must follow the helper contracts.
- `writeback_iter()` requires callers to exhaust the iterator instead of breaking early, especially for `WB_SYNC_ALL`.

Study notes:
- Read this in layers: dirtyable-memory calculation, per-domain thresholds, per-wb share calculation, throttling loop, then folio writeback helpers.
- The most important behavioral core is `balance_dirty_pages()` plus `wb_position_ratio()` and `wb_update_dirty_ratelimit()`.
