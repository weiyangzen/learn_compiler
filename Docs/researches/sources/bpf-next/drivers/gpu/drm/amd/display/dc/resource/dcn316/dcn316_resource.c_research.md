# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c

Source group: `group-001443-52ccc7af65ea`
Grouped report: `Docs/researches/groups/group-001443-52ccc7af65ea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`
- Purpose: DCN 3.1.6 resource-pool implementation, structurally very close to DCN 3.1.5 but with its own register maps, IRQ backend, hubbub sizing source, and bandwidth policy details.
- Important symbols/config: fixed register arrays use `dcn_3_1_6_*` and `dpcs_4_2_3_*` headers; `res_cap_dcn31` still names the capability table even though this is DCN316; `debug_defaults_drv` and `dcn316_res_pool_funcs` define the effective runtime policy.
- Creation path: `dcn316_resource_construct()` mirrors the 3.1.5 bring-up sequence, but uses `dal_irq_service_dcn31_create()`, `dcn3_16_ip` in hubbub sizing, and does not allocate Replay. `dcn316_create_resource_pool()` exposes the backend.
- Bandwidth/DML logic: `dcn316_populate_dml_pipes_from_context()` is simpler than 3.1.5. It sets immediate flip, zeroes DCC fractions, fills DSC input BPC, evenly derives DET from usable CRB space, asserts against `DCN3_16_DEFAULT_DET_SIZE`, and applies single-pipe special cases without the 3.1.5 pixel-rate CRB override path.
- Dependencies: same AMD DC layers as 3.1.5, with visible reuse of `dcn31_*` constructors and helpers despite the 3.1.6 target. It also depends on the external `dcn3_16_ip` DML description.
- Risks: very high duplication versus `dcn315_resource.c` means feature drift is easy; visible examples include Replay support, HDCP I2C speed, DET allocation policy, and capability flags. Cleanup repeats the same manual patterns, including IRQ destruction inside the pipe loop.
- Study notes: compare this file directly against DCN315 to see which hardware differences were expressed as true policy changes versus simple register/header substitutions.
