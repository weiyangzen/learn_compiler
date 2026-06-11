# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_hw.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_hw.c`
- Purpose: low-level Hibmc DP hardware bring-up, mode programming, link/display enablement, HPD handling, and built-in colorbar control.
- Important symbols/config: `hibmc_dp_set_tu()` computes TU integer/fraction from mode clock, `HIBMC_DP_BPP`, lane count, and link rate; `hibmc_dp_set_sst()`/`hibmc_dp_link_cfg()` program stream/timing/MSA registers; `hibmc_dp_hw_init()` sets default caps to 2 lanes at `DP_LINK_BW_8_1`, resets blocks, enables clocks/HDCP defaults.
- Dependencies: Linux MMIO/poll/delay APIs, DRM mode flags/logging, register helpers from `dp_reg.h`/`dp_comm.h`, SERDES/link/AUX helpers (`hibmc_dp_serdes_init()`, `hibmc_dp_link_training()`, `hibmc_dp_aux_init()`).
- Integration role: called from `hibmc_drm_dp.c` encoder/connector flow; owns DP-side state transitions before CRTC scanout is enabled.
- Risks/study notes: hard-coded default link caps may exceed sink or board capability until training corrects them; TU/SST math uses magic constants/rounding and spread-spectrum compensation, so precision/overflow assumptions deserve validation; colorbar path indexes `g_rgb_raw` directly from user-controlled pattern after debugfs validation.
