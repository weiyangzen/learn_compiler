# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn20/dcn20_optc.c

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn20/dcn20_optc.c`
- Purpose: DCN2.0 timing-generator extension adding ODM/DSC support, GSL grouping, DWB source routing, advanced doublebuffer/triplebuffer controls, CRC DSC/ODM modes, and vblank alignment between master/slave OTGs.
- Important symbols: `optc2_enable_crtc`, `optc2_set_gsl`, `optc2_set_gsl_source_select`, `optc2_set_dsc_config`, `optc2_get_dsc_status`, `optc2_set_odm_bypass`, `optc2_set_odm_combine`, `optc2_get_optc_source`, `optc2_align_vblanks`, `optc2_triplebuffer_lock/unlock`, `optc2_lock_doublebuffer_enable/disable`, `optc2_setup_manual_trigger`, `optc2_program_manual_trigger`, `optc2_configure_crc`, `optc2_get_last_used_drr_vtotal`; vtable `dcn20_tg_funcs`.
- Dependencies: reuses most DCN10 helpers; depends on DSC, ODM, GSL, DWB, and DRR-related core types.
- Integration role: this is the first OPTC generation where one timing generator can stitch multiple OPPs and compressed streams together, so it is the bridge from simple 1:1 pipe control to multi-segment display output.
- Risks: `optc2_align_vblanks` has nontrivial timing math and temporarily repoints update-lock ownership across OTGs; failures here would be intermittent and hardware-timing-sensitive. `optc2_set_odm_combine` asserts `opp_cnt == 2`, so wider ODM is not supported in this generation. `get_optc_source` contains a VBIOS workaround, indicating firmware/hardware state can be inconsistent.
- Study notes: the main architectural shift versus DCN10 is that `OPTC_DATA_SOURCE_SELECT` stops being a simple single-source selector and becomes a segmentation/ODM control point.
