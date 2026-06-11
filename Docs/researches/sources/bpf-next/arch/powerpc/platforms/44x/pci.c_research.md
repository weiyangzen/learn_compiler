# Research: sources/bpf-next/arch/powerpc/platforms/44x/pci.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/pci.c`
Purpose: large 4xx PCI/PCI-X/PCIe host bridge implementation covering bridge probing, OF range parsing, DMA window setup, outbound/inbound window programming, config-space access, and multiple SoC-specific PCIe init sequences.
Key symbols/config: `ppc4xx_parse_dma_ranges()`, PCI/PCI-X PMM/POM/PIM configuration helpers, `ppc4xx_pciex_port`/`ppc4xx_pciex_hwops`, per-SoC PCIe init blocks (`440SPe`, `460EX`, `460SX`, `APM821xx`, `476FPE`), custom PCIe `pci_ops`, `ppc4xx_pci_find_bridges()`.
Dependencies/integration: depends heavily on `pci.h` register definitions, OF resources, DCR/SDR access, Linux PCI host bridge framework, and platform bus init ordering.
Risks/study notes: this is the densest file in the subset; bridge setup is highly SoC-specific, some mappings are intentionally fixed-size or DT-assumption-heavy, and config reads suppress machine checks around absent devices. DMA-window validation is strict because bounce buffering is not supported here.
