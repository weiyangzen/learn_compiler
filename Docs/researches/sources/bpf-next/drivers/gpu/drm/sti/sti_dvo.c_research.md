# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_dvo.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_dvo.c`
Implements the DVO output block as a DRM bridge plus connector. Core configuration is `rgb_24bit_de_cfg`, using AWG firmware generation for 24-bit DE mode. `sti_dvo_set_mode()` selects parent clocks based on main/aux mixer, sets both DVO clocks to pixel rate, and picks the fixed config; `sti_dvo_pre_enable()` optionally generates/programs AWG code, enables clocks, enables the panel, loads LUT bytes, and enables the formatter; disable reverses that. Bind locates an LVDS encoder, attaches the bridge, creates a connector, and delegates mode enumeration/detect to a panel found from `sti,panel`. Dependencies: bridge/panel APIs, clock tree, `sti_awg_utils`, mixer encoder selection. Risks: only one output format/config is implemented; panel lookup is late and best-effort; clock enable errors log but do not always abort.
