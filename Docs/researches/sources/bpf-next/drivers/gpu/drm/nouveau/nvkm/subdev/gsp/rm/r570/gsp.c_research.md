# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/gsp.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/gsp.c`
- Purpose: r570-specific GSP RM glue that fills the `nvkm_rm_api_gsp` vtable for boot/resume, static discovery, system-info RPC, suspend/resume sizing, and MC-engine index translation.
- Important symbols/config: `r570_gsp_get_static_info()` consumes `GspStaticConfigInfo` via `NV_VGPU_MSG_FUNCTION_GET_GSP_STATIC_INFO`; `r570_gsp_set_system_info()` populates `GspSystemInfo`; `r570_gsp_set_rmargs()` fills `GSP_ARGUMENTS_CACHED`; `r570_gsp_xlat_mc_engine_idx()` maps RM MC engine constants to `nvkm_subdev_type`/instance pairs.
- Dependencies: heavy reuse of r535 helpers (`r535_gsp_msg_ntfy_add`, ACPI readers, FB static-info helper) plus r570 GR helpers (`r570_gr_gpc_mask`, `r570_gr_tpc_mask`), PCI helpers, ACPI, and Linux `video_is_primary_device()`.
- Integration role: this is the per-generation policy layer that lets generic GSP bring-up code talk to 570.144 firmware layout and topology conventions.
- Risks: `sr_data_size()` assumes WPR offsets are consistent; `get_static_info()` mutates WPR metadata when `offset_set_by_acr` is true; engine translation covers only a subset of MC indices and silently returns false otherwise.
- Study notes: the GR GPC/TPC enumeration loop is the only place here deriving runtime shader topology; ACPI population is intentionally compiled out unless both ACPI and x86 are enabled.
