## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is part of an AMDGPU NBIO 7.11.0 register shift/mask header. It defines C preprocessor constants for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV2_EPF*_0_*` address blocks. The visible content starts in the tail of `EPF3`, covers most or all of `EPF4` and `EPF5`, and begins `EPF6`; the chunk is partial and ends mid-definition.

Important symbols are entirely `#define` macros using the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Visible register groups include standard PCI config header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BARs, subsystem IDs), PCI PM capability (`PMI_CAP`, `PMI_STATUS_CNTL`), PCIe capability (`PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, status/cap2/cntl2/status2), MSI/MSI-X, SATA capability/IDP registers, vendor-specific enhanced capability, AER status/mask/severity/capability/header logs, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, and RTR timing data.

There are no functions, structs, includes, or executable logic in the visible chunk. The only configuration encoded here is hardware ABI metadata: numeric shifts and masks for extracting or setting bitfields in memory-mapped or config-space registers. Consumers elsewhere likely combine these macros with register read/modify/write helpers, but no such helpers are visible here.

The EPF blocks are highly repetitive. `EPF4`, `EPF5`, and the beginning of `EPF6` share many identical layouts, suggesting multiple endpoint functions with parallel PCIe capability layouts. Field names such as `BIF_CFG_DEV2_EPF5_0_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` are awkward but mechanically derived: the register name contains `ERR_MASK`, and the field name also ends in `MASK`.

Integration role: this header is a low-level contract between AMDGPU driver code and NBIO hardware register layout. It allows higher-level driver code to avoid hard-coded bit arithmetic when enabling PCIe features, checking link/device status, configuring MSI/MSI-X, handling AER, sizing BARs, or interpreting reset/retrain timing.

Risks and caveats:

- Since this is hardware register ABI data, a wrong shift or mask can silently corrupt unrelated bits or misinterpret device state.
- The file appears generated; manual edits would be high risk and hard to review because nearby blocks are nearly identical.
- Masks use `L` suffixes, including 32-bit-wide values like `0xFFFFFFFFL` and high-bit masks like `0x80000000L`; consumers should use appropriately unsigned register types to avoid signedness surprises.
- The chunk starts and ends in the middle of the file, so include guards, provenance comments, address constants, and later `EPF6` fields are not visible here.

Study notes: read these macros by grouping on the address block comment first, then by capability family. For practical driver work, pair each `*_MASK` with its matching `*_SHIFT`; the mask identifies the field width/location, while the shift normalizes extracted values.
