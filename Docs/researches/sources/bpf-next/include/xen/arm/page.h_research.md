# Research: sources/bpf-next/include/xen/arm/page.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/arm/page.h`
ARM Xen address-conversion helpers and P2M hooks: it defines `xmaddr_t`/`xpaddr_t`, pseudo-physical to guest/bus conversions, `virt_to_gfn`, foreign grant mapping helpers, and `set_phys_to_machine` interfaces. Dependencies span page, DMA, pgtable, Xen grant table, and Xen feature code; risks are subtle address-space distinctions (PFN/GFN/BFN/MFN), assumptions that ARM guests are HVM-only, and runtime dependence on the `phys_to_mach` rb-tree.
