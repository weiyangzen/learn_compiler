# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_hqvdp_lut.h

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_hqvdp_lut.h`
Pure coefficient/config header for HQVDP scaling filters. It defines `NB_COEF=128`, per-LUT shift constants, and multiple static 128-entry coefficient arrays (`coef_lut_a_legacy` through `coef_lut_f_*`). Integration role: `sti_hqvdp_update_hvsrc()` picks among these tables by scale factor and copies them into command buffers. ABI/tooling note: these tables are effectively hardware tuning data rather than logic; any change alters scaling characteristics directly.
