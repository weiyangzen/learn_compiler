# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/dp.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/dp.c`
Purpose: common DisplayPort output implementation, covering AUX power/xfer, sink/source training, LTTPR handling, BIOS script execution, MST ID stubs, and output init/release. Important symbols: `nvkm_dp_aux_xfer/pwr`, `lt_state`, `nvkm_dp_train_cr/eq/link/links`, `nvkm_dp_enable/disable`, `nvkm_dp_new()`, and `AMPERE_IED_HACK`. Dependencies/integration: heavily depends on `nvkm_outp`, `nvkm_ior->func->dp`, AUX/I2C, GPIO, BIOS DP tables/scripts, and DPCD constants from `dp.h`; per-generation SOR DP funcs provide the hardware programming callbacks. Risks/study notes: many hardware magic constants and BIOS-script dependencies, training error returns are coarse, and eDP AUX power sequencing is intentionally hacky; this is the core file to read for protocol flow before reading generation SOR code.
