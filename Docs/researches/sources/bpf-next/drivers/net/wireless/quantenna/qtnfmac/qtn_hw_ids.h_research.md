# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qtn_hw_ids.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qtn_hw_ids.h`
- Purpose: Quantenna PCI vendor/device IDs, chip ID constants, firmware image names, and chip-ID extraction helper.
- Important symbols: `PCIE_VENDOR_ID_QUANTENNA`, `PCIE_DEVICE_ID_QSR`, chip IDs `TOPAZ/PEARL*`, firmware paths, `qtnf_chip_id_get()`.
- Dependencies: PCI IDs and MMIO `readl`.
- Integration role: platform identification and firmware selection glue for Quantenna bus/probe code.
- Risks: chip detection masks only `QTN_CHIP_ID_MASK`; anything outside listed revisions falls through to generic handling elsewhere.
- Study notes: this is small but central for matching hardware revision to firmware image and user-visible chip naming.
