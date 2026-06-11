# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf.c`
- Purpose: RF abstraction layer that names RF types, initializes/clears RF drivers, validates channel changes, and wraps RF operations with chip PHY-register locking.
- Important symbols: `zd_rf_init_hw()`, `zd_rf_set_channel()`, `zd_switch_radio_on()/off()`, `zd_rf_patch_6m_band_edge()`, `zd_rf_generic_patch_6m()`, `rfs[]`.
- Dependencies/integration: dispatches to per-RF implementations from `zd_rf_al2230.c`, `zd_rf_al7230b.c`, `zd_rf_rf2959.c`, and `zd_rf_uw2453.c`; invoked by `zd_chip`.
- Risks: only a subset of enumerated RFs is supported; all per-RF function pointers must be populated correctly before use; channel validation is 2.4 GHz only.
- Study notes: `update_channel_int` defaults on, and individual RFs opt out if they own calibration/TX-gain handling themselves.
