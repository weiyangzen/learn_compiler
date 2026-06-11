# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_psr.h

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_psr.h`
Purpose: defines the `dmub_psr` object and its function table. Important symbols are the `dmub_psr_funcs` callbacks for copy-settings, enable, state, level, static-force, residency, sink-vtotal, and power-opt control, plus `dmub_psr_create/destroy`. Dependencies are `dc_types.h`, `dmub_cmd.h`, and forward declarations for `dc_link`. Integration role: abstract PSR control surface used by higher-level DC code without exposing the DMUB command details. Study note: the API is explicitly firmware-oriented; most methods take `panel_inst` and payload structs rather than generic display abstractions.
