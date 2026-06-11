# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce100/dce100_resource.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce100/dce100_resource.c`
- Purpose: full DCE10.0 resource-pool construction and validation logic, including register tables, object factories, capability defaults, cleanup, and stream/resource mapping.
- Important symbols: large static register tables (`*_regs`, `*_shift`, `*_mask`), `res_cap`, `plane_cap`, `dce100_*_create()` helpers, `dce100_validate_bandwidth()`, `dce100_validate_global()`, `dce100_add_stream_to_ctx()`, `dce100_find_first_free_match_stream_enc_for_link()`, `dce100_resource_construct()`, `dce100_create_resource_pool()`.
- Dependencies: many DAL subsystems are wired in here: audio, timing generators, stream/link encoders, AUX/I2C, DMCU, ABM, clock sources, IRQ service, HW sequencer, and resource-mapping helpers from other files.
- Integration role: this is the generation-specific constructor behind the generic `resource_pool` abstraction for DCE100; it creates concrete hardware blocks, installs function tables, sets `dc->caps`/`dc->debug` defaults, and connects into generic resource mapping.
- Risks/study notes: capability and validation logic is intentionally narrow in places (`plane_count > 1` rejected, video formats rejected, bandwidth mostly clock-threshold based); cleanup is manual and distributed, so creation/destruction symmetry is important; there are multiple fallback `#ifndef mm...` register definitions, which implies sensitivity to ASIC header versions.
