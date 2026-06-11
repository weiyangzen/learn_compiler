# Research: sources/bpf-next/include/drm/display/drm_scdc_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_scdc_helper.h`
- Purpose: helper API for SCDC I2C access and common scrambling/high-TMDS control operations.
- Important symbols: raw `drm_scdc_read()/write()`, byte helpers, and policy helpers `drm_scdc_get_scrambling_status()`, `drm_scdc_set_scrambling()`, and `drm_scdc_set_high_tmds_clock_ratio()`.
- Dependencies/integration: depends on `i2c_adapter`, `drm_connector`, and `drm_scdc.h` register definitions.
- Risks: return types are mixed: raw accessors are `ssize_t`, higher-level setters return `bool`, so error detail is compressed in the convenience layer. Connector-based helpers imply the I2C path is discoverable from connector state elsewhere.
- Study notes: this file is the operational companion to `drm_scdc.h`; most HDMI 2.0 scrambling setup should flow through these helpers rather than open-coding register writes.
