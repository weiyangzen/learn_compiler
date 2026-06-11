## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated AMDGPU ASIC register bitfield header for NBIO 7.11.0, specifically PCIe/BIF configuration-space fields for endpoint functions. It begins in the tail of `BIF_CFG_DEV0_EPF3_0_*`, fully covers `EPF4_0` and `EPF5_0`, and starts `EPF6_0` before ending mid-`LINK_CNTL2`.

The file defines only C preprocessor constants: `*_SHIFT` and `*_MASK` macros. Each register field has a bit offset and mask, e.g. `BIF_CFG_DEV0_EPF4_0_COMMAND__BUS_MASTER_EN__SHIFT` plus `..._MASK`. These macros are intended for low-level register packing/unpacking in AMD DRM code, not for standalone logic.

Important symbol groups visible here:

- Standard PCI config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `HEADER`, `BIST`, BARs, subsystem IDs, ROM BAR, interrupt line/pin.
- Power management: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, `SBRN`, `FLADJ`, `DBESL_DBESLD`.
- PCIe capability/control/status: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus second-generation `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI/MSI-X: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending fields, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`.
- SATA capability and IDP access registers: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, `SATA_IDP_DATA`.
- PCIe extended capabilities: vendor-specific, AER, BAR, power budget, DPA, ACS, PASID, ARI, RTR.
- Error reporting: uncorrectable/correctable status, mask, severity, AER capability control, TLP header logs, and TLP prefix logs.
- Runtime timing: `RTR_DATA1` and `RTR_DATA2` define reset, DLUP, FLR, D3hot-to-D0 timing fields and validity bit.

Dependencies are implicit: users need matching register address definitions elsewhere, likely in the adjacent NBIO register offset header. This header supplies bit layout only; it does not define access functions, types, enums, or values. Consumers would combine these masks/shifts with AMDGPU register read/write helpers.

Integration role is ABI/hardware-facing. These constants encode the hardware register contract for NBIO PCIe endpoint-function configuration blocks. Any drift from hardware specs can cause incorrect PCIe capability reporting, MSI/MSI-X setup, BAR sizing, power management behavior, reset timing, or AER handling.

Risks and gotchas:

- The chunk is highly repetitive across `EPF4_0`, `EPF5_0`, and `EPF6_0`; copy/generation errors would be hard to spot manually.
- Mask names sometimes repeat semantic terms, e.g. `..._MASK__DLP_ERR_MASK_MASK`, because the field itself is named `*_MASK`.
- Several masks cover reserved or full-width fields, so writes must preserve reserved bits unless the consuming code explicitly owns the register.
- Many fields are PCIe spec-sensitive; bit positions such as FLR, ACS, PASID, ARI, OBFF, DPA, AER, and BAR sizing affect virtualization, isolation, reset, and interrupt behavior.
- Numeric literals use `L`; consumers should avoid assumptions about signedness/width and generally operate on unsigned 32-bit register values.

Study notes: treat this as generated hardware metadata. The useful way to read it is by capability block: standard PCI config, PCIe base capability, MSI/MSI-X, SATA, AER, BAR enhancement, power budget/DPA, ACS/PASID/ARI, and RTR. For compiler or parser work, this file is a stress case for macro extraction: long identifiers, repeated register schemas across endpoint functions, comment-delimited address blocks, and consistent `REGISTER__FIELD__SHIFT/MASK` naming.
