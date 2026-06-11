# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-renesas-r61307.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-renesas-r61307.c`
- Purpose: DRM driver for Renesas R61307-based 768x1024 DSI panels with optional DT-tunable inversion, contrast, and gamma behavior.
- Important symbols/config: `R61307_MACP` gates manufacturer-command protection; `gamma_setting[][]` contains three predefined 25-byte gamma payloads indexed by `renesas,gamma`; booleans `dig_cont_adj` and `inversion` come from device properties.
- Dependencies/integration: Uses separate `vcc` and `iovcc` regulators, optional reset GPIO, DT backlight, and devm DSI attach.
- Risks: Property-derived `gamma` is not range-checked before indexing `gamma_setting`, so out-of-range DT values would access invalid memory. Panel enable mixes generic writes and DCS writes after sleep exit; ordering sensitivity is high.
- Study notes: `enable()` temporarily disables MACP protection, applies optional contrast/gamma/inversion programming, re-enables MACP, then turns the display on. This is one of the few files here with real feature knobs exposed to DT rather than a fixed vendor script only.
