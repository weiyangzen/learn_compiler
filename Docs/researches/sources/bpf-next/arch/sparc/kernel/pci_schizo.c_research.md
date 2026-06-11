# Research: sources/bpf-next/arch/sparc/kernel/pci_schizo.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_schizo.c`
- Purpose: SCHIZO/SCHIZO+/TOMATILLO PCI controller driver covering config access, IOMMU/STC init, bus scan, and rich controller/PBM/Safari/JBUS error handling.
- Important symbols: `schizo_pci_config_mkaddr()` encodes sun4u-style config addresses relative to `pci_first_busno`; `schizo_check_iommu_error_pbm()` and `__schizo_check_stc_error_pbm()` dump and clear diagnostic state; `schizo_ue_intr()`, `schizo_ce_intr()`, `schizo_pcierr_intr()`, `schizo_safarierr_intr()` decode controller and bus errors; `schizo_pbm_iommu_init()` programs per-PBM IOMMU; `schizo_pbm_hw_init()` applies chipset-specific PCI control/diagnostic settings.
- Dependencies/config: OF `reg`, `virtual-dma`, `version#`, `module-version#`, `portid`, `66mhz-capable`, `no-bus-parking`; helpers from `iommu_common.h`; low-level UPA MMIO access.
- Integration role: matches three compatibles and chooses chip type from match data; initializes PBMs, links siblings by `portid` or `portid ^ 1` for Tomatillo, then scans the bus and registers chipset-appropriate error handlers.
- Risks: diagnostic probing intentionally invalidates STC/IOMMU entries and is labeled dangerous; many hardware workarounds are chip-version dependent; Safari/JBUS error policy differs between Schizo and Tomatillo and is register-heavy.
- Study notes: Tomatillo lacks a streaming cache, so `schizo_pbm_strbuf_init()` early-outs; IOMMU defaults to a fallback DVMA aperture if `virtual-dma` is absent.
