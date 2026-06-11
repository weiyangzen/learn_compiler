# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_panel_replay.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_panel_replay.h`
- Purpose: public API for replay setup and DMUB-backed replay commands.
- Important exports: setup, panel-instance lookup, enable toggle, settings copy, update/general commands, and state query.
- Dependencies: `link_service.h`.
- Integration role: used by IRQ/error recovery and stream-setup code to manage replay without embedding DMUB details everywhere.
- Risks/study notes: API is thin and assumes callers already initialized `link->replay_settings.config`.
