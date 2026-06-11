# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c

Source group: `group-001445-bb4404952fe5`
Grouped report: `Docs/researches/groups/group-001445-bb4404952fe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`
- Purpose: defines the DCN 3.5.1 display resource pool for AMD DC, including register maps, per-block constructors/destructors, capability defaults, bandwidth validation hooks, and the top-level `dcn351_create_resource_pool()` factory.
- Important symbols/configuration: `res_cap_dcn351` fixes the hardware inventory; `plane_cap`, `debug_defaults_drv`, `config_defaults`, and `panel_config_defaults` provide default runtime policy; `dcn351_res_pool_funcs` wires this ASIC into the generic `resource_pool` interface; `dcn351_resource_construct()` is the main bring-up path.
- Register plumbing: the file is heavily macro-driven (`SR`, `SRI`, `SRII`, `NBIO_SR`, etc.) to populate static register tables for HUBP/DPP/OPP/OPTC/HUBBUB/DCCG/DSC/AUX/I2C/VMID/HWSEQ and link blocks from generated offset headers.
- Dependencies: reuses many DCN3x implementations rather than owning unique logic, notably DCN35 constructors (`dpp35_construct`, `dcn35_opp_construct`, `hubbub35_construct`, `hubp35_construct`, `dcn35_link_encoder_construct`, `dcn35_hw_sequencer_construct`) plus DML/DML2 entry points (`dml2_validate`, `dcn351_populate_dml_pipes_from_context_fpu`, `dcn351_update_bw_bounding_box_fpu`).
- Integration role: this is the per-ASIC bridge between generic DC state management and concrete hardware objects. `resource_construct()` fills common audio/stream-encoder/link resources after this file creates the underlying pool objects. Bandwidth validation is delegated to DML2 and then paired with `dcn35_decide_zstate_support()`.
- Risks: `dcn31_link_enc_create_minimal()` uses `>` instead of `>=` against `num_dig_link_enc`, so `eng_id == ENGINE_ID_DIGA + num_dig_link_enc` would index `link_enc_regs` out of bounds; `dcn351_get_preferred_eng_id_dpia()` indexes `dpia_to_preferred_enc_id_table` with no bounds check; IRQ destruction sits inside the pipe loop, which is structurally odd and depends on `dal_irq_service_destroy()` nulling the pointer.
- More visible quirks: the comment says “DCN3.5 has 6 DPIA” while `usb4_dpia_count` is set to 4; bring-up still seeds legacy DML with `dcn3_5_soc`/`dcn3_5_ip` rather than the 3.5.1 symbols declared in the header, showing partial reuse/migration.
- Study notes: read this as a template specialization of DCN35. The real ASIC deltas are concentrated in capability tables, register list headers (`dcn_3_5_1_*`), DML2 callbacks, and a few policy toggles such as `support_eDP1_5`, `notify_dpia_hr_bw`, and `enable_double_buffered_dsc_pg_support`.
