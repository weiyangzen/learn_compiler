# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_format.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_format.c`
- Purpose: define MDP pixel-format descriptors and default CSC matrices, then resolve DRM fourcc/modifier pairs to hardware-specific `msm_format` records.
- Important symbols: `csc_convert[]` for RGB/YUV transforms; macro families create many `msm_format` table entries; `mdp_formats[]` covers linear RGB/YUV and `mdp_formats_ubwc[]` covers compressed UBWC layouts; `mdp_get_format()` selects table by modifier and finds matching fourcc; `mdp_get_default_csc_cfg()` returns default matrices.
- Dependencies: DRM format/modifier constants, `msm_format` definition from `mdp_format.h`, MDP XML enums for fetch/chroma/BPC constants.
- Integration role: canonical format metadata source used by plane programming, SMP calculation, scanout addressing, and CSC decisions.
- Risks: tables are hand-authored and hardware-specific; unsupported modifiers fail hard; UBWC entries deliberately alias some ARGB/XRGB formats onto ABGR-native hardware ordering, so callers must trust the table rather than infer channel layout from fourcc alone.
- Study notes: `num_planes` includes metadata planes for UBWC formats; P010 is modeled as “loose” linear or UBWC with `MSM_FORMAT_FLAG_DX` to capture unpack alignment quirks.
