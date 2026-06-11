# Research: sources/bpf-next/drivers/gpu/drm/gma500/cdv_intel_dp.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/cdv_intel_dp.c`
Purpose: Cedarview DP/eDP stack implementing AUX/I2C-over-AUX, EDID/DPCD reads, mode validation/fixup, M/N ratio setup, link training, sink power management, eDP panel/backlight sequencing, and connector properties. Important symbols: local `i2c_algo_dp_aux_*` helpers, `struct cdv_intel_dp`, AUX native read/write functions, `cdv_intel_dp_mode_fixup`, `cdv_intel_dp_set_m_n`, `cdv_intel_dp_start_link_train`, `cdv_intel_dp_complete_link_train`, and `cdv_intel_dp_init()`. Dependencies/integration: sits on top of PSB register access, generic GMA encoders/connectors, EDID helpers, BIOS-derived eDP info, and Cedarview clock gating. Risks/study notes: this is legacy pre-modern-DP-helper code with many retries/timeouts and magic training tables, eDP power sequencing is tightly stateful (`panel_on`, VDD, backlight delays), and some failure cleanup is asymmetrical; study link training and AUX paths first because they dominate behavior and fragility.
