# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bna_hw_defs.h

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bna_hw_defs.h`
- Purpose: driver-side hardware definitions layered over `bfi_reg.h`, focused on interrupts, doorbells, queue formats, and default limits.
- Important symbols/configuration: default resource caps (`BFI_ENET_DEF_*`), `bna_reg_addr_init()` choosing CT vs CT2 register sets, interrupt classification/mask macros (`BNA_IS_MBOX_INTR`, `bna_mbox_intr_enable/disable`), interrupt status fetch/ack helpers, and doorbell builders for queue producer indices and interrupt blocks.
- Dependencies/integration: used by `bna_init()` through `bna_reg_addr_init()`, and intended for datapath/interrupt code that programs queue and interrupt block doorbells. Local descriptor structs mirror the firmware-visible layouts from `bfi_enet.h`.
- Risks/study notes: behavior is mostly encoded in macros with read/modify/write side effects. CT/CT2 differences are hidden behind setup macros, so debugging usually requires checking both selected register addresses and selected bit masks.
