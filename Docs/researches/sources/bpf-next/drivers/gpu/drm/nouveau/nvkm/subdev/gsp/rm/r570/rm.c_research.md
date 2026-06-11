# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/rm.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/rm.c`
- Purpose: assembles r570 RM implementations and WPR sizing policies for different GPU families.
- Important symbols/config: five `nvkm_rm_wpr` presets (`libos2`, `libos3`, `gh100`, `gb10x`, `gb20x`), `r570_api`, and exported `r570_rm_*` impl structs.
- Dependencies: `rm/rm.h`, `nvrm/gsp.h`, and many r535/r570 API vtables defined elsewhere.
- Integration role: selects firmware heap policy and API mix-in for specific chip families; newer chips reuse many r535 engine paths but swap GSP/client/fbsr/disp/fifo/gr/OFA pieces.
- Risks: WPR constants are magic-heavy and differ subtly by family (`heap_size_non_wpr`, `rsvd_size_pmu`, `offset_set_by_acr`); wrong table selection would corrupt firmware layout.
- Study notes: this file is the generation-to-chip-family dispatch table for the RM layer.
