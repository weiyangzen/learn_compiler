# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_irq_private.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_irq_private.h`
**Purpose:** private ISYS IRQ register/state helpers. **Key symbols:** `isys_irqc_state_get/dump`, `isys_irqc_reg_store/load`. **Deps/integration:** layered on global register indices and generic device access; used for diagnostics and low-level control. **Risks/study notes:** like `isys_dma_private.h`, this header defines non-`static` functions and can cause ODR/linkage problems if included in multiple C files; bounds checking is assert-only.
