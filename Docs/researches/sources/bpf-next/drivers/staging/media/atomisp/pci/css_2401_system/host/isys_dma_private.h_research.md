# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_dma_private.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_dma_private.h`
**Purpose:** private register load/store helpers for ISYS DMA. **Key symbols:** `isys2401_dma_reg_store`, `isys2401_dma_reg_load`. **Deps/integration:** wraps base-address arithmetic and generic device access. **Risks/study notes:** these are non-`static` function definitions in a header, which is a multiple-definition risk unless build usage guarantees a single includer; load path prints every access, so using it in hot/debug-disabled paths could still be noisy depending on `ia_css_print`.
