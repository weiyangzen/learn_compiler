# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv17.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv17.c`
- Purpose: Internal NV17+ TV encoder implementation, covering load detection, mode enumeration/validation, DPMS, preparation, programming, and connector properties for SDTV/HDTV component output.
- Important symbols/configuration: `nv42_tv_sample_load()`, `nv17_tv_detect()`, `nv17_tv_get_modes()`, `nv17_tv_mode_valid()`, `nv17_tv_mode_fixup()`, `nv17_tv_dpms()`, `nv17_tv_prepare()`, `nv17_tv_mode_set()`, `nv17_tv_commit()`, `nv17_tv_create_resources()`, `nv17_tv_set_property()`, `nv17_tv_create()`. Module param `nouveau_tv_norm` seeds default norm.
- Dependencies/integration: Uses `tvmodesnv17.c` norm/filter tables, DAC load sampling, DFP helpers for CTV/FP-scaler interaction, GPIO control for TVDAC pins, and standard DRM TV properties.
- Risks: Detection heuristics vary by chipset and may be unreliable; SDTV versus CTV paths diverge significantly; properties can trigger live hardware programming and modeset reprobes.
- Study notes: The key split is `TV_ENC_MODE` versus `CTV_ENC_MODE`. SDTV uses the internal TV encoder/filter path; HD/component uses a CTV path layered over flat-panel-style timing/scaling.
