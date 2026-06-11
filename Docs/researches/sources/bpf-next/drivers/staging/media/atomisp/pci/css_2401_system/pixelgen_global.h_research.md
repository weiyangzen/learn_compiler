# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/pixelgen_global.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/pixelgen_global.h`
**Purpose:** global config types for pixel-generator modes, colors, masks, deltas, and sync generation. **Key symbols:** `isp2401_sync_generator_cfg_t`, `pixelgen_tpg_mode_t`, `pixelgen_tpg_cfg_t`, `pixelgen_prbs_cfg_t`. **Deps/integration:** higher-level code can describe synthetic frame generation without touching registers directly. **Risks/study notes:** comments say these duplicate parts of other global headers, indicating schema duplication and possible drift risk.
