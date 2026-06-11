# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/isys_irq_global.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/isys_irq_global.h`
**Purpose:** register indices and default register values for ISYS IRQ controllers. **Key symbols:** `ISYS_IRQ_*_REG_IDX` and `*_REG_VALUE` macros. **Deps/integration:** consumed by `isys_irq.c` and private helpers. **Risks/study notes:** defaults are blanket `0xFFFF` masks/clears/enables, so any finer-grained interrupt policy must be layered elsewhere.
