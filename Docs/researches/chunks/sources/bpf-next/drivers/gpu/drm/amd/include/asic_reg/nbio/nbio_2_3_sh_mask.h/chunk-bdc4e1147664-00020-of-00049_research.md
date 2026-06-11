## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for PCIe configuration space fields of SR-IOV virtual functions `VF25`, `VF26`, `VF27`, and the beginning of `VF28`.

Important symbol pattern:

- `BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>_MASK`
- Address block comments identify repeated per-VF register blocks, e.g. `nbio_nbif0_bif_cfg_dev0_epf0_vf26_bifcfgdecp`.

Visible register groups include standard PCI/PCIe configuration and extended capability fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, BARs, subsystem IDs, ROM base, interrupt fields, PCIe capability/control/status, link capability/control/status, MSI/MSI-X capability fields, vendor-specific extended capabilities, Advanced Error Reporting, ATS, and ARI.

Dependencies are implicit: this header has no visible functions or includes in the chunk, only preprocessor constants. Consumers are expected to combine these masks/shifts with register read/write helpers elsewhere. The constants are ABI/binary-tooling relevant because they encode exact hardware bit positions for PCIe/NBIO register layouts.

Integration role: this file supplies low-level register layout metadata for AMD DRM/AMDGPU NBIO code. The per-VF repetition suggests it supports SR-IOV virtual function configuration decoding or programming. The fields cover interrupt setup (`MSI_*`, `MSIX_*`), PCIe link management (`LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `LINK_*2`), function reset and access enables (`DEVICE_CNTL`, `COMMAND`), and PCIe error reporting (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`, header/TLP prefix logs).

Risks and gotchas:

- This is highly mechanical generated data; manual edits risk introducing silent hardware bitfield corruption.
- Many names repeat across VFs with only the VF number changed, so copy/paste or search-based edits can easily hit the wrong function.
- Some macros naturally contain doubled wording such as `_MASK_MASK` because the field name itself ends in `MASK`; this is likely intentional naming, not necessarily a typo.
- The chunk starts mid-definition and ends with a truncated `VF28_PCIE_ATS_ENH_CAP_LIST__NEXT_PTR_MASK`, so the visible text is not a complete compilable file view.
- Mask widths vary between 8-bit, 16-bit, and 32-bit register fields; consumers must use the correct register access width and apply shifts consistently.

Study notes: treat this as hardware schema, not executable logic. To understand behavior, map a register group such as `DEVICE_CNTL2` or `PCIE_UNCORR_ERR_STATUS` across VFs and observe that each VF has the same field layout. The meaningful semantics live in the field names and bit positions; actual policy, sequencing, and error handling will be in code that includes this header.
