# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_4_ppt.c

Source group: `group-001604-3aeb2606d9af`
Grouped report: `Docs/researches/groups/group-001604-3aeb2606d9af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_4_ppt.c`
- Purpose: APU-oriented SMU13.0.4 backend with its own PMFW message map, simplified table set, watermark programming, clock-limit handling, metrics export, and reset/performance-policy behavior.
- Important symbols/configuration: `smu_v13_0_4_message_map`, `smu_v13_0_4_feature_mask_map`, and `smu_v13_0_4_table_map` bind this PMFW ABI; `smu_v13_0_4_init_smc_tables()` only allocates watermarks/DPM clocks/metrics tables; `smu_v13_0_4_get_gpu_metrics()` emits `gpu_metrics_v2_1`; `smu_v13_0_4_set_soft_freq_limited_range()` uses dedicated per-domain messages instead of the generic indexed-clock SMU13 flow; `SMU_13_0_4_UMD_PSTATE_*` are hardcoded profile clock anchors.
- Dependencies: built on `smu_v13_0.c` common helpers plus 13.0.4 PMFW schema headers and `smu_cmn` table/message utilities. It marks `smu->is_apu = true`, which is a meaningful integration distinction.
- Integration role: provides the APU-specific `ppt_funcs` for clock policy, watermarks, sensor reads, and reset handling; for exact IP `13.0.4` it also uses a special mailbox base index via `smu_v13_0_4_init_msg_ctl()`.
- Risks: DPM handling is narrower than discrete backends; GFX uses fine-grained min/max limits while other clocks come from table indices; several outputs use hardcoded intermediate UMD state values; `force_clk_levels()` only supports a subset of clocks; disable path in `system_features_control()` carries an S4-specific reset workaround that is easy to regress.
- Study notes: read `ppt_funcs` first, then `init_smc_tables`, metrics readers, watermark programming, `get_dpm_ultimate_freq`/`set_soft_freq_limited_range`, and `set_performance_level`; note the reversed indexing for `FCLK`/`MCLK` DPM tables.
