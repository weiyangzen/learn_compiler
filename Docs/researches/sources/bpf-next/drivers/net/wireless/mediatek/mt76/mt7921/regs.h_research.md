# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/regs.h

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/regs.h`
- Purpose: MT7921-specific register definitions layered on top of shared `mt792x_regs.h`.
- Important symbols: MDP registers, WFDMA interrupt enables/masks, ring bases, HIF remap register, WFSYS reset, and WTBL update registers.
- Dependencies: includes `../mt792x_regs.h`; consumed across init, MAC, PCI, and PM code.
- Integration role: local register ABI for MT7921-family code, especially DMA/interrupt handling and WTBL operations.
- Risks: this file intentionally exposes only a subset of the full address space; correctness depends on PCI remap logic in `pci.c` for many of these addresses.
- Study notes: pair this with `pci.c` address mapping and `init.c`/`mac.c` call sites to distinguish raw register semantics from transport remapping.
