# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper_fpu.c

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper_fpu.c`
- Purpose: implements the DML2 validation/programming pipeline, optimization loop, clock/watermark extraction, DET recalculation, and DML2.1-aware copy/prepare helpers.
- Important symbols: `initialize_dml2_ip_params`, `initialize_dml2_soc_bbox`, `initialize_dml2_soc_states`, `dml2_validate_and_build_resource`, `dml2_validate_only`, `dml2_extract_dram_and_fclk_change_support`, `dml2_copy`, `dml2_create_copy`.
- Dependencies: pulls together policy init, translation helpers, SubVP helpers, resource-management hooks, DML mode-support/programming entry points, and scratch structures embedded in `dml2_context`.
- Integration role: this is the actual orchestration layer: build display config, run support checks, optionally optimize, program DML, map DC pipes, verify DET, then push clocks/watermarks/registers back into `dc_state`.
- Risks: optimization logic is intentionally narrow; several paths assume `stream_count > 0` and read `streams[0]`; G6 temp-read handling adds special-case state selection that can diverge from normal lowest-state logic.
- Study notes: call order is important: translation → mode support → optional optimization → mode programming → pipe mapping → DET verification/retry → output extraction.
