# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/pixelgen_local.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/pixelgen_local.h`
**Purpose:** local state struct for the pixel generator block. **Key symbols:** `pixelgen_ctrl_state_t` with PRBS, sync-generator, and TPG register mirrors. **Deps/integration:** consumed by pixelgen private accessors. **Risks/study notes:** purely structural, but it reflects a large control surface that likely needs exact register ordering.
