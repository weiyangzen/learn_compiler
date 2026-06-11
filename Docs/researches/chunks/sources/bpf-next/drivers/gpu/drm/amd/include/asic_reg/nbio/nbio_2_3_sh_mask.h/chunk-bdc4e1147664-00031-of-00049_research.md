## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMD NBIO 2.3 register bitfield header. It contains `#define` constants for register field shifts and masks, mostly for PCIe configuration space exposed by virtual functions `VF22` through `VF26`. The chunk begins in the tail of `VF22`, fully covers `VF23`, `VF24`, `VF25`, and ends mid-`VF26`.

Important symbols are all macro pairs of the form:

- `...__FIELD__SHIFT`
- `...__FIELD_MASK`

Visible register groups include PCI config identity/control fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST), BARs (`BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`), PCIe capability blocks (`PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, status variants), MSI/MSI-X registers, vendor-specific enhanced capability headers, AER registers, ATS capability/control, and ARI capability/control.

There are no functions, types, includes, or build directives in this chunk. Its dependency surface is the C preprocessor: consumers use these constants to extract or program bitfields in MMIO/config-space register values. The repeated naming encodes hardware hierarchy: `BIF_CFG_DEV0_EPF0_VF##_0_*`.

Integration role is low-level hardware ABI description for the AMD GPU driver. These constants likely back register read/modify/write helpers elsewhere; correctness depends on exact numeric masks and shifts matching the ASIC register specification.

Risks and maintenance notes:

- The file is highly repetitive and probably generated; hand edits are risky.
- Many fields repeat identically across VFs, so copy/paste or generator drift would be hard to spot by review.
- Some masks are 16-bit-width fields (`0xFFFFL`, `0x8000L`), others are full 32-bit fields (`0xFFFFFFFFL`, `0x80000000L`); consumers must use compatible integer widths.
- The chunk is partial: `VF22` and `VF26` are incomplete here, so do not infer full coverage from this view.
- For field extraction, use `(value & MASK) >> SHIFT`; for writes, preserve unrelated bits unless the target register is known to be fully owned.

Study notes: this is not algorithmic code; the main learning value is mapping PCIe concepts to hardware bitfields: MSI/MSI-X setup, AER status/mask/severity, link capability/control/status, ATS, ARI, BARs, and standard PCI command/status fields.
