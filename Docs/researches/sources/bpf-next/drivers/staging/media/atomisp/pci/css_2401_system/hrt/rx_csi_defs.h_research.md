# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/rx_csi_defs.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/rx_csi_defs.h`
**Purpose:** CSI RX frontend register definitions, IRQ bits, lane-status bit positions, and packet-header bitfields. **Key symbols:** `_HRT_CSI_RX_*` register indices/widths, lane-enable enums, IRQ bit constants, and packet/data-format header constants. **Deps/integration:** used by CSI RX private helpers and any FE programming code. **Risks/study notes:** mixes register layout with protocol constants; comments preserve superseded “old Arasan frontend IRQs,” useful for archaeology but a source of confusion.
