# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_intr.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_intr.h`
Purpose: interrupt MMIO register layout plus inline mask/credit helpers.
Important symbols/configuration: `struct vnic_intr_ctrl`, `struct vnic_intr`; inline APIs for mask/unmask, returning interrupt credits, reading credits, and reading legacy PBA status. `vnic_intr_return_credits()` packs `credits`, `unmask`, and `reset_timer` into one register write.
Dependencies/integration: called from interrupt/NAPI completion paths elsewhere in ENIC.
Risks: credit return protocol is hardware-specific; misuse can lose interrupts or leave queues masked.
Study notes: credit-based interrupt handling is explicit here, unlike simpler line-based NICs.
