# Research: sources/bpf-next/arch/sparc/kernel/pci_sabre.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_sabre.c`
- Purpose: Sabre/Hummingbird PCI host-bridge driver with IOMMU setup, APB bridge fixups, error interrupt handling, and bus scan.
- Important symbols: `sabre_ue_intr()` and `sabre_ce_intr()` log DMA/ECC faults; `sabre_register_error_handlers()` clears AFSRs then requests UE/CE/PCIERR IRQs; `apb_init()` reprograms Sun Simba/APB bridge command/status/latency fields; `sabre_probe()` maps controller/config space, clears interrupt registers, parses `virtual-dma`, and initializes the IOMMU.
- Dependencies/config: uses `psycho_iommu_init()`/`psycho_check_iommu_error()` from the shared psycho path, OF `reg`, `virtual-dma`, `upa-portid`, and match data to distinguish Hummingbird.
- Integration role: handles `compatible = "pci108e,a001"` and `"pci108e,a000"`, sets Sabre-specific AFSR/AFAR/CSR offsets, scans a single root bus, and stores the PBM globally.
- Risks: explicitly rejects multiple Sabre controllers via a static `once`; `virtual-dma` size handling is hardcoded to a few apertures; APB assumptions only apply when the downstream bridge matches Simba IDs.
- Study notes: non-Hummingbird systems infer Hummingbird mode by scanning CPU nodes for `SUNW,UltraSPARC-IIe`; the root bus is assumed to be bus 0 and only one controller is considered supported.
