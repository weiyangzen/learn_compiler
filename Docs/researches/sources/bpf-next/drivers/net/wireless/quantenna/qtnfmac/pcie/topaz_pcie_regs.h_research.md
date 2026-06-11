# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie_regs.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie_regs.h`
This file provides Topaz register offsets and interrupt IDs for DMA completion, IPC4, control interrupts, and legacy INTx handling. Its integration role is low-level hardware binding for `topaz_pcie.c`. Study note: the interrupt-number macros (`TOPAZ_RC_*`) are part of the host/endpoint contract, not just local convenience constants.
