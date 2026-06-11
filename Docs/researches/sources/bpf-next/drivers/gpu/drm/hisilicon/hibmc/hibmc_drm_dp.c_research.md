# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_dp.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_dp.c`
- Purpose: DRM connector/encoder glue for the Hibmc DP output, including mode validation, hotplug detection, AUX registration, and HPD threaded IRQ handling.
- Important symbols/config: connector mode fetches EDID through `drm_edid_read()`, detect path optionally uses cached HPD IRQ state plus DPCD/branch sink-count queries, mode validation compares `mode->clock * BPP` against current trained link budget.
- Dependencies: Hibmc DP hardware API, DRM probe/atomic helpers, DP capability helpers, `dp_comm.h`/`dp_config.h`.
- Integration role: bridges generic DRM object lifecycle to DP hardware/link code; invoked from `hibmc_kms_init()` when DP hardware is present.
- Risks/study notes: `drmm_encoder_init(..., NULL, DRM_MODE_ENCODER_TMDS, ...)` leaves encoder funcs to helper callbacks only; `mode_valid` uses current negotiated caps, so validation before training may reflect defaults rather than sink limits; HPD ISR branches solely on `irq_status & BIT(2)`.
