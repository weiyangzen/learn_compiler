# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h

Source group: `group-001444-c2c816c6fc65`
Grouped report: `Docs/researches/groups/group-001444-c2c816c6fc65_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h`
- Purpose: public DCN3.2 resource-layer contract. It exposes resource-pool APIs, SubVP/FPO/DET/MALL-related helpers, and the runtime register-list macros used by ASIC-specific `.c` constructors.
- Important symbols/config: `DCN3_2_*` constants define DET sizing, compbuf minimums, MALL block geometry, DCFCLK floors, SubVP limits, and cursor/cache sizing assumptions. `struct dcn32_resource_pool` is just a `resource_pool` wrapper. `subvp_high_refresh_list` and `subvp_active_margin_list` encode resolution/refresh allowlists.
- Dependencies: includes only `core_types.h`, but most declarations depend on the wider DC core (`dc`, `dc_state`, `pipe_ctx`, DML pipe structs, `panel_cntl`, LUT/transfer-function objects). `dcn3_2_ip` and `dcn3_2_soc` are external DML model descriptors.
- Integration role: shared interface for DCN3.2-family implementations such as `dcn32_resource_helpers.c` and later variant pools like DCN3.2.1/3.5. The large macro block is the register schema consumed after `REG_STRUCT`/`BASE`/`SRI_*` are defined in variant constructors.
- Risks: macro-heavy register definitions are brittle and hard to audit; duplicated entries exist in some lists (`DP_SEC_METADATA_TRANSMISSION`, `HDMI_METADATA_PACKET_CONTROL`, `DIG_FE_CNTL`, some DPP registers), which may be intentional but increase drift risk. Prototype reuse across generations means behavioral differences can hide behind the same interface.
- Study notes: treat the bottom half as a hardware block catalog: clock source, ABM, audio, stream/link encoder, DPP/OPP, AUX, DWBC/MMHUBBUB, DSC, MPC, OPTC, HUBP/HUBBUB, DCCG, VMID, I2C. The top half is the policy/control API.
