# Research: sources/bpf-next/net/mac80211/rate.c

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/rate.c`
- Purpose: core mac80211 rate-control framework: algorithm registration/selection, STA initialization/update callbacks, TX rate table assembly, and user mask enforcement.
- Important symbols:
  - Algorithm registry: `ieee80211_rate_control_register()`, `ieee80211_rate_control_unregister()`, `ieee80211_rate_control_ops_get()`, `rate_control_alloc()`.
  - STA lifecycle hooks: `rate_control_rate_init()`, `rate_control_rate_init_all_links()`, `rate_control_rate_update()`, `rate_control_tx_status()`.
  - TX selection pipeline: `rate_control_get_rate()` asks the RC algorithm for initial rates, then `ieee80211_get_tx_rates()` fills/fixes rate tables for hardware that needs a full retry chain.
  - Mask enforcement helpers: `rate_control_cap_mask()`, `rate_idx_match_*()`, `rate_control_apply_mask()`, `rate_control_apply_mask_ratetbl()`.
  - Low-rate fallback: `rate_control_send_low()` / `__rate_control_send_low()` for control, no-ack, multicast, or no-data cases.
- Dependencies/configuration:
  - Default algorithm comes from `CONFIG_MAC80211_RC_DEFAULT` and module param `ieee80211_default_rc_algo`.
  - Debugfs support under `CONFIG_MAC80211_DEBUGFS` exposes current RC name.
  - Interacts with driver callbacks `drv_link_sta_rc_update()` and `drv_sta_rate_tbl_update()` when stations are uploaded.
- Integration role: abstraction layer between mac80211 TX/RX status handling and pluggable RC algorithms such as minstrel HT.
- Risks:
  - MLO is explicitly unsupported for software RC in `rate_control_rate_init()`; current code warns and returns.
  - Mask application can downgrade across VHT/HT/legacy families; changes here affect correctness of user-configured rate masks and driver-provided rate tables.
  - Some paths assume valid chanctx presence via `vif.bss_conf.chanctx_conf`; missing contexts are WARNed and skipped.
- Study notes:
  - Understand the distinction between selecting a primary rate (`get_rate`) and materializing a retry table (`ieee80211_get_tx_rates`).
  - User masks apply both to live TX decisions and to cached per-STA tables.
