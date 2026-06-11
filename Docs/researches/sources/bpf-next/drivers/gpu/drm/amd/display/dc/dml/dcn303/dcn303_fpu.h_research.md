# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn303/dcn303_fpu.h

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn303/dcn303_fpu.h`
- Purpose: public declarations for DCN303 bounding-box update/init helpers.
- Important symbols: `dcn303_fpu_update_bw_bounding_box()` and `dcn303_fpu_init_soc_bounding_box()`.
- Dependencies: opaque external display-core types.
- Integration role: lightweight hook from DCN303 resource code into the FPU/DML setup logic.
- Risks: same as the corresponding `.c`: callers depend on global mutable SoC/IP state managed elsewhere.
- Study notes: no extra DCN303-only utility functions are exposed; all special behavior is internal to the implementation.
