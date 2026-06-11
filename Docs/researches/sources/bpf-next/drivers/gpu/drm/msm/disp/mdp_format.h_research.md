# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_format.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_format.h`
- Purpose: declare `msm_format` and format-flag helpers shared across MSM display code.
- Important symbols: `enum msm_format_flags`, component-order constants `C0_G_Y`..`C3_ALPHA`, `struct msm_format`, and macros `MSM_FORMAT_IS_YUV/DX/LINEAR/TILE/UBWC`.
- Dependencies: `mdp_common.xml.h` for fetch/chroma/BPC enums.
- Integration role: common ABI for format lookups and pipe programming.
- Risks: “tile” vs “UBWC” is derived from `fetch_mode` plus compression flag, so incorrect table metadata would misclassify hardware behavior.
- Study notes: `tile_height` is explicit format metadata, relevant to address/layout handling even though these files do not program it directly.
