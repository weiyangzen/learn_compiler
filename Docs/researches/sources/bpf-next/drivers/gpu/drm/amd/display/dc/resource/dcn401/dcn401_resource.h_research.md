# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.h

Source group: `group-001445-bb4404952fe5`
Grouped report: `Docs/researches/groups/group-001445-bb4404952fe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.h`
- Purpose: public header plus the bulk of DCN401 runtime register-list macros.
- Important symbols: `struct dcn401_resource_pool`, `TO_DCN401_RES_POOL`, constructor prototype, and exported DCN401 helpers for plane patching, bandwidth validation, mcache prep, tiling defaults, vstartup, and power-profile selection.
- Macro content: this header defines most DCN401 register surfaces used by the `.c` file, including HUBP, ABM, VPG, stream encoder, link encoder, DPP, OPP, DSC, OPTC, HUBBUB, and DCCG register-list macros.
- Dependencies: includes `core_types.h`, `dcn32/dcn32_resource.h`, and `dcn401/dcn401_hubp.h`; the macros rely on the `SR*`/`SRI*` family supplied by the `.c` implementation context.
- Integration role: the header is both API surface and hardware-description layer. It supplies the compile-time macro expansions that let `dcn401_resource.c` build register tables without hardcoding every field there.
- Risks/study notes: because so much register metadata lives here, it is effectively part of the implementation, not a thin declaration header. For DCN401 research, this file is the quickest map of which hardware subfeatures were added or expanded, especially DPP sharpening/EASF, HUBP MALL/mcache state, CRC paths, and extended DCCG clock controls.
