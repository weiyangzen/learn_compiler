# Chunk Research: chunk_6f8a8c16d60d_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 32342-34765

## Scope

This chunk is a generated AMD NBIO 7.9.0 register shift/mask header slice. It exports C preprocessor constants for bit-field extraction and construction, not functions or executable logic. The visible range contains 2,146 `#define` entries: 1,074 `__SHIFT` constants and 1,072 `_MASK` constants. The count is intentionally uneven in this chunk because the line range ends inside `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL`, after two shift defines and before the remaining shift/mask defines.

The chunk starts at the tail of virtual function 2 (`VF2`) PCIe extended capability definitions, fully covers virtual function 3 (`VF3`) and virtual function 4 (`VF4`) BIF config decode blocks, and covers most of virtual function 5 (`VF5`) through the first two ARI control shifts.

## APIs And Exports

The only exported interface is the macro namespace consumed by AMDGPU code and AMD register helpers:

- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>__SHIFT` gives a field bit offset.
- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>_MASK` gives the field mask in the register word.
- Register groups are identified by nearby `//BIF_CFG...` comments and, for full VF blocks, `// addressBlock: aid_nbio_nbif0_bif_cfg_dev0_epf0_vf<n>_bifcfgdecp`.

The visible VF2 tail covers `MSIX_PBA`, vendor-specific enhanced capability headers, advanced error reporting, header/TLP prefix logs, ATS capability/control, and ARI capability/control masks.

The full VF3 and VF4 blocks each expose the same PCI/PCIe configuration register field families:

- Basic PCI config identity/control/status: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class code fields, cache/latency/header/BIST fields, BARs 1-6, CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and their PCIe capability 2/link 2 variants.
- MSI/MSI-X fields: MSI capability list, message control, address/data fields, mask/pending fields, 64-bit aliases, MSI-X capability list, MSI-X message control, MSI-X table, and MSI-X pending bit array.
- Vendor-specific and AER fields: vendor-specific enhanced capability list/header/scratch registers, AER capability list, uncorrectable/correctable error status/mask/severity fields, AER capability/control, header logs, and TLP prefix logs.
- ATS/ARI extended capability fields: ATS enhanced capability list/cap/control and ARI enhanced capability list/cap/control.

The visible VF5 block repeats the same pattern as VF3/VF4 from `VENDOR_ID` through most of the ATS/ARI section, but the chunk cuts off in `PCIE_ARI_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The constants are compile-time data used by register access helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, and direct mask operations in AMDGPU NBIO code. Runtime behavior emerges only when consumers combine these masks with offset constants from the paired offset header and perform MMIO/config-space reads or writes.

The apparent ordering follows PCI configuration layout order inside each virtual function:

1. Conventional PCI header fields.
2. PCIe capability block.
3. MSI and MSI-X capabilities.
4. Vendor-specific and AER extended capabilities.
5. ATS and ARI extended capabilities.

## State Modeled

The macros describe hardware-visible state for SR-IOV-style virtual functions behind device 0, endpoint function 0:

- Enable/control bits such as memory access, bus mastering, interrupts, relaxed ordering, no-snoop, FLR initiation, completion timeout, LTR, atomic operations, OBFF, and ARI/ATS enables.
- Status bits for PCI errors, pending transactions, link training, negotiated link speed/width, data link active, correctable/uncorrectable PCIe AER events, and equalization status.
- Capability fields that report supported payload sizes, link widths/speeds, MSI/MSI-X structure, ATS invalidate queue depth, ARI next function number, and feature support.
- Log fields for PCIe AER TLP headers and TLP prefixes.
- BAR/ROM/table/PBA offset fields whose masks expose address-bearing register bits rather than ordinary boolean flags.

The header does not own state. It names and bounds fields that hardware/firmware/driver code can read, write, or decode elsewhere.

## Dependencies

Primary dependencies visible or implied by this chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h` provides the paired register offsets, with names such as `reg...`/`cfg...`; this chunk only provides field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` includes this header and uses NBIO masks with AMDGPU register helper macros for NBIO 7.9.0 programming.
- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` also includes this header as part of NBIO RAS integration, although the visible RAS code mostly wires interrupt IDs rather than using the VF field macros directly.
- Common AMDGPU register macros (`REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and variants) depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention used here.
- Related generated NBIF/NBIO headers for other IP versions share nearly identical VF field names, so consumers may be conditionally compiled against several IP-specific register maps.

## Risks

- Because this is generated hardware-definition material, manual edits are high risk. A single wrong mask or shift silently corrupts register programming or field decoding.
- The VF blocks are repetitive. Copy/paste or generator drift can create subtle per-VF mismatches that are difficult to notice in review. VF3 and VF4 appear structurally complete in this chunk; VF5 is partial only because of the chunk boundary.
- Many masks use `L`-suffixed constants and include 32-bit high-bit masks such as `0x80000000L`. Type width and signedness assumptions should remain consistent with the existing AMDGPU register macros.
- Some register concepts intentionally overlap in PCI/MSI layouts, such as MSI 32-bit/64-bit address/data/mask aliases. Consumers must use the correct capability interpretation rather than assuming all names represent independent storage.
- The chunk has no local validation logic. Build success mainly verifies macro syntax, not semantic correctness against the NBIO 7.9.0 hardware specification.

## Unresolved Cross-Chunk References

- Lines before 32342 contain the beginning of the `VF2` block and the immediately preceding VF2 MSI-X capability/table definitions. This chunk begins at `BIF_CFG_DEV0_EPF0_VF2_MSIX_PBA`, so a complete VF2 summary requires the previous chunk.
- Lines 34766-34769 complete `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL` with `ARI_FUNCTION_GROUP__SHIFT` and all three masks. The next chunk is needed for the complete VF5 ARI control register.
- Lines after 34772 begin the `VF6` address block, which is outside this chunk but likely repeats the same generated VF register layout.
- Whole-file integration also depends on the header guard, earlier non-VF NBIO register masks, and later VF blocks not visible here.
