# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/gr.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/gr.h`
- Purpose: extracted graphics-engine control ABI for context-buffer discovery, topology queries, scrubber handles, WAR init, and ZCULL info.
- Important symbols/config: `NV2080_CTRL_INTERNAL_STATIC_GR_GET_CONTEXT_BUFFERS_INFO_PARAMS`, `NV2080_CTRL_GPU_GET_FERMI_GPC_INFO_PARAMS`, `NV2080_CTRL_GPU_GET_FERMI_TPC_INFO_PARAMS`, `NV2080_CTRL_GR_GET_ZCULL_INFO_PARAMS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used by r570 GR support to size context buffers, enumerate GPC/TPC topology, and fetch ZCULL alignment data.
- Risks: “FERMI” naming is legacy even though used on newer chips; engine-context-property indices are raw numeric slots, so callers need stable shared interpretation.
- Study notes: `KGRAPHICS_SCRUBBER_HANDLE_*` suggests GR scrubber setup uses hard-coded handle conventions across the RM boundary.
