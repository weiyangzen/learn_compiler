# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c

Source group: `group-001445-bb4404952fe5`
Grouped report: `Docs/researches/groups/group-001445-bb4404952fe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`
- Purpose: DCN 3.6 resource-pool implementation, structurally very close to DCN351 but adapted to 3.6 register definitions, IRQ service, HWSEQ layout, and a few policy defaults.
- Important symbols/configuration: `res_cap_dcn36`, `debug_defaults_drv`, `dcn36_res_pool_funcs`, and `dcn36_resource_construct()` play the same roles as in DCN351; `dcn36_hwseq_create()` uses a DCN36-specific HWSEQ register list; `dcn35_validate_bandwidth()` and `dcn35_update_bw_bounding_box()` are reused rather than 3.6-specific wrappers.
- Register/config deltas: NBIO scratch registers use BX2 constants defined locally; `optc_regs_init` adds CRC32 data registers; HWSEQ sources come from `HWSEQ_DCN36_REG_LIST()` in the header; offset/mask headers are `dcn_3_6_0_*`.
- Dependencies: mostly reuses DCN35/DCN31 component constructors and policies (`dpp35_construct`, `hubp35_construct`, `dccg35_create`, `pg_cntl35_create`, `dcn35_hw_sequencer_construct`, `dcn35_populate_dml_pipes_from_context_fpu`), so this file is more of a retargeted assembly layer than a new implementation.
- Integration role: wires DCN36 into generic resource construction and DML2 validation while preserving the older DCN3.5-style resource inventory and link/stream encoder topology.
- Risks: the same `dcn31_link_enc_create_minimal()` bound check issue exists here; `dcn36_get_preferred_eng_id_dpia()` also lacks range checking; the resource destructor again destroys IRQ service from inside the per-pipe loop; the comment still says “DCN3.5 has 6 DPIA” while the count is hard-set to 4.
- Notable behavior differences from DCN351: `root_clock_optimization.bits.symclk32_le` is enabled here; `debug_defaults_drv` adds `disable_timeout = true`; `sequential_ono` is enabled for `hw_internal_rev >= 0x40`; `disable_hbr_audio_dp2` is forced in config; timing generator mask list is `DCN3_6`.
- Study notes: treat this as an incremental fork from DCN351. The main learning value is in the changed register tables and a few policy/capability flags, not in new object-lifecycle patterns.
