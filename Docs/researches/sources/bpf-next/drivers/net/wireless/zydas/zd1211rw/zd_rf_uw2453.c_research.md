# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_uw2453.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_uw2453.c`
- Purpose: UW2453 backend with the most explicit algorithmic behavior: PLL lock probing, autocal fallback, per-channel synth/VCO programming, and TX gain selection from EEPROM integration values.
- Important symbols: `UW2453_REGWRITE()`, `uw2453_std_synth`, `uw2453_std_vco_cfg`, `UW2453_AUTOCAL_VCO_CFG`, `uw2453_txgain[]`, `struct uw2453_priv`, `uw2453_init_hw()`, `uw2453_set_channel()`.
- Dependencies/integration: uses `chip->pwr_int_values[]` directly for TX gain and disables generic channel-integration updates via `rf->update_channel_int = 0`; allocates backend-private state with `kmalloc_obj`.
- Risks: PLL lock detection depends on interrupt register polling and vendor quirks; `found_config + 1` is intentionally odd and worth preserving; out-of-range TX integration values are logged and skipped rather than failing.
- Study notes: init writes base CR state, RF base registers, tries standard VCO configs on channel 1, falls back to autocal if no lock, and stores the chosen config for later channel changes.
