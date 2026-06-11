# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/p54pci.h

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/p54pci.h`
Purpose: PCI register, descriptor, and private-structure definitions for `p54pci`. Important symbols: interrupt/control bit masks, packed CSR layout `p54p_csr`, ring descriptor/control structs, MMIO access macros `P54P_READ/P54P_WRITE`, and `struct p54p_priv`. Integration role: defines the hardware-facing PCI transport ABI used by `p54pci.c`. Risks/study notes: packed CSR/dma structures and raw MMIO macros mean layout assumptions are critical; TX/RX ring sizes are fixed in this header.
