# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_1.c

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_1.c`
Purpose: UMC v6.1/v6.1.2 RAS implementation for Vega20/Arcturus-class hardware, including ECC counter management and UE address retirement.

Important symbols/configuration: `umc_v6_1_channel_idx_tbl` maps `(umc_inst, ch_inst)` to channel indices. `umc_v6_1_enable_umc_index_mode()` and companions manage an RSMU-side UMC index mode. `get_umc_6_reg_offset()` computes register stride. `umc_v6_1_query_correctable_error_count()` reads per-chip CE counters and also inspects `MCUMC_STATUS` for SRAM CE. `umc_v6_1_query_error_address()` reconstructs retired pages from UMC error address plus channel index.

Dependencies/integration: uses `amdgpu_ras`, `amdgpu_umc`, generated `rsmu` and `umc` headers, DF cstate control on Arcturus, and generic `amdgpu_ras_block_hw_ops`. It branches on `adev->asic_type` to choose v6_1_1 vs v6_1_2 register sets.

Integration role: supplies the older-style RAS backend where register access is direct and address reconstruction is simpler than v12.0.

Risks: UMC index mode toggling and DF C-state gating are operationally important; missing restoration would affect later accesses. Channel-index mapping is table-driven and critical to bad-page retirement correctness. There is duplicated lower-chip/higher-chip logic that is easy to desynchronize.

Study notes: this file is a good reference for the “classic” amdgpu UMC pattern: disable index mode if needed, loop channels, read counters/status, clear counters, and reconstruct PA from channel-hashed UMC address pieces.
