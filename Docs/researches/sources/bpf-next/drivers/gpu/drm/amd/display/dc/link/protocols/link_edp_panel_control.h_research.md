# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_edp_panel_control.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_edp_panel_control.h`
- Purpose: public API for eDP panel features and sequencing.
- Key symbols: broad declaration set for panel mode, backlight, PSR, Replay, ILR, ALPM, readiness waits, power control, and ASSR.
- Dependencies: shared link types via `link_service.h`.
- Integration/risk/study notes: the breadth of declarations reflects that eDP-specific behavior is centralized in one module rather than split across PSR/backlight/power submodules.
