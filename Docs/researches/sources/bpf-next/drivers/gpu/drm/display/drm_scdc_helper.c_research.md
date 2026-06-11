# Research: sources/bpf-next/drivers/gpu/drm/display/drm_scdc_helper.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_scdc_helper.c`
- Purpose: low-level HDMI 2.0 SCDC transport and convenience helpers for scrambling state and TMDS clock-ratio control over the DDC I2C bus.
- Important symbols: `drm_scdc_read()`, `drm_scdc_write()`, `drm_scdc_get_scrambling_status()`, `drm_scdc_set_scrambling()`, `drm_scdc_set_high_tmds_clock_ratio()`.
- Dependencies/integration: talks to SCDC slave address `0x54` using `i2c_transfer()`. Higher HDMI helpers/drivers are expected to call these around high-rate modes and hotplug recovery.
- Behavior: read uses a two-message I2C transaction; write allocates a temporary `offset + payload` buffer. Scrambling and TMDS clock-ratio helpers do read-modify-write on `SCDC_TMDS_CONFIG`; clock-ratio writes sleep 1–2 ms per spec after update.
- Risks: failures are mostly collapsed to `false` in the boolean helpers, so callers lose detailed errno unless using raw read/write APIs. There are no retries. The doc comment warns SCDC state is lost on disconnect/power events and must be restored even without a full modeset.
- Study notes: this file is pure transport/control, not policy. The interesting integration point is the need to combine it with connector detect/hotplug handling so scrambler/ratio state is re-applied after sink reconnects.
