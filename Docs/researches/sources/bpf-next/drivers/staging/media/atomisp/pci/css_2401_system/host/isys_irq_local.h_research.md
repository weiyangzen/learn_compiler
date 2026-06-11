# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_irq_local.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_irq_local.h`
**Purpose:** local state struct for ISYS IRQ controller snapshots. **Key symbols:** `isys_irqc_state_t`. **Deps/integration:** used by private get/dump helpers. **Risks/study notes:** `clear` is omitted because the register is write-only; callers should not assume a complete mirror of hardware state.
