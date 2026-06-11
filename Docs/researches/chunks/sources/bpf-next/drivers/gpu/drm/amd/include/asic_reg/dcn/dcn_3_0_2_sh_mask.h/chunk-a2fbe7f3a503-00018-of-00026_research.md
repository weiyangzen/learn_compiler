## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

Purpose: this chunk is a generated-style register field header for AMD DCN 3.0.2 display hardware. It defines `__SHIFT` and `__MASK` macros for MMIO bitfields, not executable logic. The visible region covers DisplayPort transport/control (`DP4_*`), DCIO/UNIPHY/GPIO/AUX/power-sequencing blocks, DSC encoder blocks (`DSC_TOP*`, `DSCCIF*`, `DSCC*`), and DSC performance monitoring (`DC_PERFMON19_*`).

Important symbols/configuration:
- `DP4_DP_MSE_*`, `DP4_DP_MSA_*`, `DP4_DP_MSO_*`, `DP4_DP_DSC_*`, `DP4_DP_SEC_*`, `DP4_DP_DB_CNTL`, `DP4_DP_ALPM_CNTL`: field encodings for DP stream allocation, timing, metadata/secondary packet scheduling, DSC enablement, double-buffer handoff, and low-power link behavior.
- `DC_GENERICA/B`, `UNIPHY[A-E]_*`, `DCIO_*`, `LVTMA_*`, `BL_PWM_*`: clock muxing, PHY/link lane routing, soft reset, panel power sequencing, and backlight PWM control.
- `DC_GPIO_*`, `PHY_AUX_CNTL`, `DC_GPIO_AUX_CTRL_*`, `AUXI2C_PAD_ALL_PWR_OK`: GPIO/DDC/AUX/HPD pad mode, pull-up, receive-enable, slew/termination, pad power, and signal-strength controls.
- `DSC_TOP[01]_*`, `DSCCIF[01]_*`, `DSCC[01]_*`: two DSC instances with nearly mirrored control surfaces for clock gating, input format, slice layout, PPS programming, memory power state, error counters, and rate-buffer status.
- `DC_PERFMON19_*`: perf counter selection, run/stop policy, interrupt status/ack, and counter readback for the DSC-related perfmon block.

Dependencies: the header is purely declarative and depends on matching register address definitions and MMIO access helpers elsewhere in the AMD display stack. Its naming scheme assumes consumers use paired address macros plus these field masks/shifts in read/modify/write helpers. No local functions, types, or tests are visible in this chunk.

Integration role: this file is ABI-adjacent hardware description data. Driver code uses it to program display pipelines without hardcoding bit positions. The repeated per-instance namespaces (`DSC0`/`DSC1`, `UNIPHYA`-`UNIPHYE`, `DDC1`-`DDC5`/`VGA`, `GSP8`-`GSP11`) suggest generated replication across hardware blocks; consistency here is critical because higher-level driver logic will assume these encodings exactly match silicon.

Risks:
- No type safety or semantic checks; any caller can mix wrong shift/mask/register families.
- Large replicated macro sets are vulnerable to copy-generation defects that are hard to spot in review.
- Hardware-facing fields such as double-buffer pending/ack, underflow/overflow status, and power/reset controls are easy to misuse and can cause timing-sensitive failures.
- DSC PPS/rate-control tables are especially brittle: incorrect field widths or wrong instance selection would silently corrupt compression setup.
- This chunk ends mid-definition, so completeness/consistency of the trailing `DSCC1` block cannot be assessed from the prompt alone.

Study notes:
- Read by block, not linearly: `DP4_*` transport controls, then `DCIO/UNIPHY/GPIO`, then `DSC`.
- Treat `__SHIFT`/`__MASK` pairs as atomic; build a small mental map of each register rather than memorizing macro names.
- The mirrored instance pattern is the key shortcut: once `DSCC0_*` is understood, `DSCC1_*` is mostly the same namespace rebased to a second hardware unit.
- For DSC, focus first on `DSCCIF_CONFIG*`, `DSCC_CONFIG*`, and `DSCC_PPS_CONFIG*`; the error/perfmon registers are observational rather than core bring-up controls.
