# Research: sources/bpf-next/arch/parisc/lib/iomap.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/lib/iomap.c`
- Purpose: implements Linux `ioread*`/`iowrite*`/`ioport_map` APIs for PA-RISC by tagging indirect addresses into synthetic regions and dispatching through an `iomap_ops` table.
- Important symbols/deps: `INDIRECT_ADDR`, `ADDR_TO_REGION`, `IOPORT_MAP_BASE`, `struct iomap_ops`, `ioport_ops`, `iomem_ops`, `iomap_ops[8]`, and the exported `ioread*`, `iowrite*`, `*_rep`, `ioport_map`, `ioport_unmap`, `pci_iounmap`. Risk/study notes: behavior depends on address-bit encoding rather than explicit object type; direct-access fast paths dereference raw pointers, while indirect paths rely on region table entries `[0]` and `[7]`, so unsupported tagged regions would be unsafe.
