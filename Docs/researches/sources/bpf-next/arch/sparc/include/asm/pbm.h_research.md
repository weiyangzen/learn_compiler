# Research: sources/bpf-next/arch/sparc/include/asm/pbm.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pbm.h`
- Purpose: SPARC PCI bus-module pseudo-driver state shared with PCI device probing.
- Key symbols/config: `struct linux_pbm_info` records PROM identity and first bus number plus `pci_bus *`; `struct pcidev_cookie` links a Linux PCI device to PBM state and the corresponding PROM node.
- Dependencies/integration: used by PCI host bridge code and OBP-aware PCI drivers; depends on `pci.h`, `oplib.h`, and `prom.h`.
- Risks/study notes: the header preserves sparc64-style PBM abstractions even though the comment says sparc only has `pcic`, so there is intentional compatibility layering here.
