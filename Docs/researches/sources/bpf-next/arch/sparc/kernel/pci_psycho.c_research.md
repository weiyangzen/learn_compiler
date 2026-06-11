# Research: sources/bpf-next/arch/sparc/kernel/pci_psycho.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_psycho.c`
- Purpose: PSYCHO/U2P PCI controller driver with controller/PBM init, shared-IOMMU handling across sibling PBMs, streaming-buffer setup, and extensive error interrupt reporting.
- Important symbols: `psycho_ue_intr()` and `psycho_ce_intr()` decode controller ECC error registers; `psycho_register_error_handlers()` requests UE/CE/PCIERR IRQs and enables ECC/PCI error bits; `psycho_pbm_strbuf_init()` configures PBM-local streaming buffers; `psycho_probe()` discovers siblings by `upa-portid`, shares IOMMU if needed, and initializes PBM A/B-specific registers.
- Dependencies/config: uses helpers from `iommu_common.h` and `psycho_common.h`, `psycho_iommu_init()`, `psycho_pcierr_intr`, OF `reg` and `upa-portid`, and optional Starfire hookup.
- Integration role: binds `compatible = "pci108e,8000"`, populates per-PBM register addresses, and adds each PBM to the global root list while cross-linking siblings.
- Risks: several interrupts are intentionally shared and some `request_irq()` results are ignored; error handling assumes controller-specific IRQ property ordering; sibling linkage and shared-IOMMU ownership require careful cleanup paths.
- Study notes: PBM A/B selection is inferred from bits in `reg[0].phys_addr`; controller-level init enables arbitration and applies an erratum workaround by disabling DMA-write/PIO-read sync.
