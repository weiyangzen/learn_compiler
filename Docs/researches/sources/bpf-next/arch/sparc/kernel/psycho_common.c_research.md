# Research: sources/bpf-next/arch/sparc/kernel/psycho_common.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/psycho_common.c`
- Purpose: shared PCI/IOMMU/streaming-buffer support for Psycho-derived host bridges.
- Important symbols: `psycho_check_stc_error()`, `psycho_check_iommu_error()`, `psycho_pcierr_intr()`, `psycho_iommu_init()`, `psycho_pbm_init_common()`.
- Key behavior: reads and clears streaming-buffer diagnostic state, records IOMMU tag/data error entries, decodes PCI AFSR/AFAR faults, initializes IOMMU register addresses and TSB base, and fills common `pci_pbm_info` fields.
- Dependencies/integration: tied to `pci_pbm_info`, `iommu`, `strbuf`, UPA MMIO helpers, `iommu_table_init()`, and PCI error-scanning helpers.
- Risks/study notes: diagnostic-mode probing is explicitly dangerous because dirty streaming-buffer lines can be invalidated; error handling is largely forensic after potential corruption; `psycho_iommu_init()` only accepts 64K/128K TSB sizing from this visible code.
