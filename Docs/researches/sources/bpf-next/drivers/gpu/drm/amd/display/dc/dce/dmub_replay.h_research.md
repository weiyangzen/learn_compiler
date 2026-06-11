# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_replay.h

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_replay.h`
Purpose: defines the `dmub_replay` object and its callback table. Important API points are state/enable, copy-settings, power optimization, general command dispatch, coasting-vtotal control, residency, and combined power-opt+coasting-vtotal programming. Dependencies are `dc_types.h`, `dmub_cmd.h`, and forward-declared `dc_link`. Integration role: the replay counterpart to `dmub_psr.h`, exposing a compact vtable-driven interface to the rest of DC. Study note: unlike PSR, Replay exposes a generic command channel in the public API, hinting that firmware evolution is expected.
