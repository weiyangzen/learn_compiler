# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/rm.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/rm.c`
- Purpose: assembles the r535 RM implementation tables.
- Important symbols: `r535_wpr_libos2`, `r535_wpr_libos3`, `r535_api`, `r535_rm_tu102`, `r535_rm_ga102`.
- Dependencies: `rm/rm.h`, `nvrm/gsp.h`, and all per-submodule API tables referenced in `r535_api`.
- Integration role: central registration point mapping chipset families to WPR sizing policy and the correct per-generation API vtables.
- Risks: static composition means missing function tables fail only at runtime integration; libos2/libos3 WPR constants are generation-sensitive boot parameters.
- Study notes: TU102 uses `libos2` heap sizing; GA102 switches to `libos3` and a larger minimum heap override.
