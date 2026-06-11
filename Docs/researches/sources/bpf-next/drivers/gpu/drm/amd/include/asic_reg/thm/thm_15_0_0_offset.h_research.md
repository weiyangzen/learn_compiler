# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_15_0_0_offset.h

Source group: `group-001556-d4d32ba3c602`
Grouped report: `Docs/researches/groups/group-001556-d4d32ba3c602_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_15_0_0_offset.h`
Purpose: register address map for the `thm_thm_SmuThmDec` thermal block at base `0x59800`. The file is entirely preprocessor constants: register offsets plus a `*_BASE_IDX` for each register.

Important symbols/configuration:
- Thermal control/status: `regTHM_TCON_CUR_TMP`, `regTHM_TCON_HTC`, `regTHM_TCON_THERM_TRIP`, `regTHM_SW_TEMP`, `regCG_MULT_THERMAL_CTRL`, `regCG_MULT_THERMAL_STATUS`, `regCG_THERMAL_RANGE`.
- Local thermal telemetry/config: `regTHM_TCON_LOCAL2` through `regTHM_TCON_LOCAL15`, `regTHM_DIE1_TEMP`..`regTHM_DIE3_TEMP`, `regTHM_PWRMGT`.
- Sideband/remote management interfaces: `regSMUSBI_*`, `regSBTSI_REMOTE_TEMP`, `regSBRMI_*`, `regSMBUS_*`, `regSMUSBI_ALERT`.
- Every `*_BASE_IDX` is `0` in this header, so callers likely add only the block-relative offset unless another addressing layer exists elsewhere.

Dependencies/integration role:
- Meant to be included by low-level AMD GPU thermal/SMU code that performs MMIO or indirect register access.
- Integrates with bitfield interpretation headers such as the matching `thm_15_0_0_sh_mask.h`; this file alone gives location, not field layout.

Risks:
- No typing or validation; using the wrong ASIC-generation header silently targets the wrong register layout.
- Mixed domains in one block (thermal, SBI, RMI, SMBus) raise the chance of accidental misuse if code assumes all symbols are temperature-only.
- `reg` prefix differs from the `mm` prefix used in older-generation headers, so mechanical cross-version reuse is error-prone.

Study notes:
- Read this together with the mask/shift header to reconstruct full register semantics.
- The grouping shows the block evolved beyond pure thermal sensing into board-management and remote telemetry/control.
