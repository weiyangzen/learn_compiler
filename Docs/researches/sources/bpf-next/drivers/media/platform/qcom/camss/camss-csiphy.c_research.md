# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy.c`
- Purpose: generic V4L2/media-entity wrapper for CSIPHY, handling formats, pad ops, clock-rate selection, runtime power, IRQ wiring, stream start/stop, and subdevice registration.
- Important symbols: `formats_8x16`, `formats_8x96`, and `formats_sdm845` describe supported media bus codes and BPP; `csiphy_set_clock_rates()` derives the timer clock from sensor link frequency; `csiphy_stream_on()` optionally programs `base_clk_mux` then calls `res->hw_ops->lanes_enable()`.
- Dependencies/integration: depends on `camss_get_link_freq()`, clock/regulator helpers, PM runtime, media graph linking, and the hardware-op vtable from `camss-csiphy-*.c`; `csiphy_link_setup()` captures downstream `csid_id`, which is later used for combo-mode clock mux programming.
- Risks/study notes: clock-rate selection is name-driven via `csiphy_match_clock_name()`, so resource-name mismatches break runtime programming; `csiphy_try_format()` copies source-pad format from `MSM_CSID_PAD_SINK` rather than `MSM_CSIPHY_PAD_SINK`, which is a cross-module constant dependency and easy maintenance hazard; unsupported format codes fall back to UYVY/default BPP with warnings instead of hard failure.
