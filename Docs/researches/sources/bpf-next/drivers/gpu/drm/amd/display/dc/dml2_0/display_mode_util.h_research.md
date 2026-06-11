# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_util.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_util.h`
- Public header for the legacy utility layer, exporting math helpers, debug printers, and plane/pipe mapping helpers.
- It depends on `display_mode_core_structs.h` for all DML types and on `cmntypes.h` plus DML logging/assert headers for kernel-side integration.
- Integration role: this is the reusable helper surface for both calculation code and driver consumers that need to inspect or post-process DML results.
- Risks: function naming and signatures are stable API-like surface area; any change here propagates widely because the helpers expose core structs directly rather than opaque handles.
- Study note: the header groups utilities by purpose cleanly; it is the quickest index into what common operations the legacy DML implementation expects.
