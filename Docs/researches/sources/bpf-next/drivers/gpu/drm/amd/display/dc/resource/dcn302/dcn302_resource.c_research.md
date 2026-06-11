# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`
- Purpose: DCN 3.0.2 resource-pool implementation for the Dimgrey Cavefish family, structurally similar to DCN301 but scaled to 5 display pipes and with PSR/OEM-I2C support.
- Important symbols/configuration: `res_cap_dcn302` sets 5 TG/OPP/DPP/stream encoders/DSCs and 16 VMIDs; `debug_defaults_drv` keeps PP-lib WM range enabled; `panel_config_defaults` enables PSR by default; `dc->caps` adds MALL sizing, `max_v_total`, and `vtotal_limited_by_fp2`.
- Dependencies: DCN30/20 constructors for most blocks, `dmub_psr_create()`, `link_service` for OEM DDC creation, DML/FPU hooks via `dcn302_fpu_*`, and `dal_irq_service_dcn302_create()`.
- Integration role: `dcn302_resource_construct()` assembles the whole pool, installs `dcn302_res_pool_funcs`, initializes the DML instance from `dcn3_02_soc`/`dcn3_02_ip`, and optionally creates `pool->oem_device` from VBIOS OEM I2C metadata.
- Risks: teardown has the same repeated-manual-free pattern and destroys IRQs inside a per-pipe loop; shared global DML state is patched in place; there is visible comment drift (`num_3dluts` comment says `//3` while `res_cap_dcn302.num_mpc_3dlut` is `2`), so comments are not fully trustworthy.
- Study notes: this is a good reference for the “mid-size” DCN3 resource recipe before HPO/Replay features appear in DCN31.
