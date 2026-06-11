# Research: sources/bpf-next/drivers/gpu/drm/tegra/dsi.h

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/dsi.h`
Purpose: Tegra DSI register definitions, timing/packet macros, and the small enum mapping pixel formats to hardware `DSI_CONTROL_FORMAT`.

Important symbols/configuration:
- Register/bitfield map for power, host control, control, trigger, status, packet sequencing, timing, pad control, ganged mode.
- Timing helper macro: `DSI_TIMING_FIELD(value, period, hwinc)`.
- Format enum: `enum tegra_dsi_format` with `16P`, `18NP`, `18P`, `24P`.

Dependencies:
- None beyond inclusion by `dsi.c`.

Integration role:
- Hardware description layer for all MMIO programming in `dsi.c`.

Risks:
- Most fields are literal hardware encodings; mismatched use with video vs host mode or single vs ganged mode will break transfer/display behavior.
- `DSI_TIMING_FIELD` embeds hardware-specific decrement semantics via `hwinc`; callers must supply the right offset.

Study notes:
- `dsi.c` uses these macros very directly, so the header is worth reading alongside the configuration functions rather than in isolation.
