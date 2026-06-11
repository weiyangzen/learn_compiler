# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/gsp.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/gsp.h`
- Purpose: core 570-series GSP/RM ABI header containing large firmware-visible structs for static info, system info, WPR metadata, SR metadata, boot args, and heap sizing constants.
- Important symbols/config: `GspStaticConfigInfo`, `GspSystemInfo`, `GspFwWprMeta`, `GSP_ARGUMENTS_CACHED`, `GspFwSRMeta`, `GSP_FMC_BOOT_PARAMS`, plus `GSP_FW_HEAP_PARAM_*` sizing constants.
- Dependencies: `nvrm/nvtypes.h` and `engine.h`.
- Integration role: central contract between Nouveau’s RM shims and GSP firmware for boot layout, topology discovery, power management, and firmware handoff.
- Risks: these are large packed ABI structs with union overlays and many firmware-interpreted offsets; any mismatch is catastrophic. Several fields are documented as TODO/misplaced, signaling inherited ABI debt.
- Study notes: `GspFwWprMeta` is the key structure to understand WPR layout; r570 code updates only selected offsets post-ACR, not the whole struct.
