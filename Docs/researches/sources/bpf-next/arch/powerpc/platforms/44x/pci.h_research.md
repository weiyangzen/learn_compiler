# Research: sources/bpf-next/arch/powerpc/platforms/44x/pci.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/pci.h`
Purpose: register/macro definition header for 4xx PCI, PCI-X, and PCIe host bridge logic.
Key symbols/config: complete register offsets for `PCIX0_*`, `PCIL0_*`, PCIe DCR/SDR/UTL/config-space blocks, bit definitions (`GPL_DMER_MASK_DISA`, `PESDRx_RCSSET_*`, `PECFG_*`), and enums for port type/link width.
Dependencies/integration: consumed by `pci.c` and effectively defines the binary interface to several 4xx bridge implementations.
Risks/study notes: pure hardware-contract layer; many constants are SoC-family-specific variants of similar blocks, so mixing the wrong compatible/init path with these definitions would misprogram hardware.
