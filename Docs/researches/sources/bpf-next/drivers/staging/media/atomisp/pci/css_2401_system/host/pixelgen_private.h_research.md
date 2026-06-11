# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/pixelgen_private.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/pixelgen_private.h`
**Purpose:** private register access and state dump helpers for the pixel generator. **Key symbols:** `pixelgen_ctrl_reg_load/store`, `pixelgen_ctrl_get_state`, `pixelgen_ctrl_dump_state`. **Deps/integration:** uses `PixelGen_SysBlock_defs.h`, device access, and base-address tables; supports synthetic input generation and debug. **Risks/study notes:** function linkage is macro-controlled via `STORAGE_CLASS_PIXELGEN_C`; dump output contains a duplicate “hcnt mask” line where `vcnt mask` was likely intended.
