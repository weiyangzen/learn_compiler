# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-lxd-m9189a.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lxd-m9189a.c`
- Purpose: Generated MIPI-DSI driver for the LXD M9189A panel using a small EK79007AD3-specific command set.
- Important symbols: the vendor command macros (`EK79007AD3_GAMMA*`, `EK79007AD3_PANEL_CTRL3`), `m9189_reset()`, and `m9189_on()` define the whole bring-up.
- Configuration/integration: resources are a single `"power"` regulator plus required `"reset"` and `"standby"` GPIOs; the fixed mode is 1024x600, 4 lanes, RGB888, video burst.
- Runtime flow: prepare enables the regulator, deasserts standby, performs the reset sequence, and runs `m9189_on()` in LPM; `disable()` enters sleep mode and reasserts standby; `unprepare()` asserts standby/reset and removes power.
- Risks: `disable()` never sends `SET_DISPLAY_OFF`, only sleep-in; the driver mutates `mode_flags` between LPM and non-LPM in different phases, so later command ordering matters.
- Study notes: this is one of the smallest DSI drivers in the set and shows the generated-driver style: a few symbolic command names, hard-coded sleeps, and almost no abstraction.
