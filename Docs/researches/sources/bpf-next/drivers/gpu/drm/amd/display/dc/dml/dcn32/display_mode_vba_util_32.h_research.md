# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_util_32.h

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_util_32.h`
DCN3.2 VBA utility declaration surface: it exposes the calculation API that turns pipe/link/clock inputs into DSC delay, swath/DET sizing, ODM mode, MALL/VM usage, urgent/prefetch/watermark timing, bandwidth support, and flip/pstate decisions. It depends on shared DML enums/structs plus `vba_vars_st`, `DmlPipe`, and `soc_bounding_box_st`, so this header is effectively the contract between DCN32 policy code and the generated-style math engine. Main risk is interface fragility: most functions take large parallel arrays with implicit units and per-surface indexing, so call-site misalignment or wrong enum/rotation/tile interpretation can silently corrupt results; study it by grouping functions into pipeline stages rather than reading alphabetically.
