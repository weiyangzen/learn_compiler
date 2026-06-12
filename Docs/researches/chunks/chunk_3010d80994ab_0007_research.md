# Chunk Research: chunk_3010d80994ab_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 14607-17041

## Scope

This chunk is a data-only slice of the generated AMD NBIO 7.4 register shift/mask header. It defines C preprocessor constants for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_EPF0_VF*_0_*`, mostly for SR-IOV virtual functions.

The range starts inside the VF8 PCIe Advanced Error Reporting area, immediately after the tail of `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_CORR_ERR_STATUS`, and continues through the complete VF9, VF10, and VF11 address blocks. It then includes the beginning and middle of the VF12 block through the mask constants for `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP2`. The next VF12 register, `DEVICE_CNTL2`, begins after this requested line range.

The visible address blocks are:

- continuing `nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp` fields from a previous chunk
- `nbio_nbif0_bif_cfg_dev0_epf0_vf9_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp`
- beginning of `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp`

## APIs And Data Defined

- The public API surface is generated `#define` constants named like `BIF_CFG_DEV0_EPF0_VF9_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF0_VF9_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- `__SHIFT` macros provide bit positions. Most one-bit fields use shifts such as `0x0`, `0x1`, or `0xf`; multi-bit fields expose the starting bit, such as `DEVSEL_TIMING__SHIFT 0x9`, `MAX_READ_REQUEST_SIZE__SHIFT 0xc`, and `PORT_NUMBER__SHIFT 0x18`.
- `_MASK` macros provide the already-shifted bit masks, using `L`-suffixed integer constants. Examples include `COMMAND__BUS_MASTER_EN_MASK 0x0004L`, `LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK 0x03F0L`, and full-width logging masks such as `PCIE_HDR_LOG0__TLP_HDR_MASK 0xFFFFFFFFL`.
- This chunk contains 2,138 visible `#define` lines: 1,074 shift macros and 1,064 mask macros. The small mismatch is expected because the requested range starts and ends inside larger register groups.
- VF9, VF10, and VF11 each expose the same complete per-VF shape in this range, including standard PCI header fields, PCIe capability fields, MSI/MSI-X capability fields, vendor-specific enhanced capability fields, AER fields, ATS fields, and ARI fields.
- VF12 is partial in this chunk. It includes standard PCI header fields, BAR/subsystem/ROM/capability pointer/interrupt fields, PCIe capability, device capability/control/status, link capability/control/status, and `DEVICE_CAP2`. Later VF12 v2 capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI fields are outside the requested range.
- The VF8 portion is also partial. It covers the tail of correctable AER status plus correctable error masks, advanced error capability/control, header log words, TLP prefix log words, ATS enhanced capability/capability/control, and ARI enhanced capability/capability/control.

Major visible register families include:

- Standard PCI config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCI Express base capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS`.
- PCIe capability version 2 fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2` for VF9 through VF11; VF12 stops after `DEVICE_CAP2` in this chunk.
- MSI/MSI-X fields for VF9 through VF11: MSI capability list/control/address/data/mask/pending macros, 64-bit variants, and MSI-X table/PBA control fields.
- Vendor-specific enhanced capability fields for VF9 through VF11: capability list header, vendor-specific header, and vendor-specific payload words.
- PCIe AER fields: enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- ATS and ARI fields: enhanced capability list headers, ATS queue/page/global invalidate/control fields, and ARI function-group/next-function/control fields.

## Control Flow

There is no runtime control flow in this chunk. The file is a generated preprocessor contract consumed by AMDGPU/NBIO code and register helper macros.

The usual consuming flow is:

1. A C source or generated register table includes the NBIO offset header and this matching `nbio_7_4_sh_mask.h` field header.
2. Code names a register field through token-pasted macros or direct constants.
3. The register accessor reads a PCIe config/MMIO register value, applies the mask and shift, and either extracts a field or merges a new field value before writing.
4. Hardware state is changed or observed through the actual register access, not through this header itself.

Because this slice is macro-only, it affects control flow only indirectly. A wrong shift or mask would make later conditional code see the wrong capability/status bit or program the wrong control bit.

## State And Data Effects

- The chunk itself has no mutable state, no function calls, and no side effects.
- Its constants describe hardware state layout for per-VF PCI/PCIe configuration registers.
- State observed by consumers includes PCI command/status bits, BAR/subsystem/interrupt configuration, negotiated PCIe link speed/width, device and link status, MSI/MSI-X state, AER status bits, TLP header/prefix logs, ATS capability/control state, and ARI capability/control state.
- State programmed by consumers can include command enables, PCIe error reporting enables, payload/read request sizes, FLR initiation, link control bits, v2 device/link controls, MSI/MSI-X enable/mask/table fields, AER masks/severity, ECRC enable bits, ATS ATC enable, and ARI forwarding/group controls.
- VF9, VF10, and VF11 are structurally repeated. Consumers may rely on that generated regularity to address the same field across multiple virtual functions by substituting the VF number.

## Dependencies

- This header depends on the matching NBIO 7.4 register-offset definitions, typically in `nbio_7_4_offset.h`, to provide register addresses. This chunk only defines field layout, not register offsets.
- Consumers depend on AMDGPU/NBIO register access helpers that combine offsets, masks, and shifts when reading or updating fields.
- PCI/PCIe semantics come from the hardware register map and PCIe capability definitions: standard config-space header, PCIe capability, MSI/MSI-X, PCIe extended capabilities, AER, ATS, and ARI.
- The exact generated naming convention is a dependency. Token-pasting code expects the `BIF_CFG_DEV0_EPF0_VF<number>_0_<REGISTER>__<FIELD>__SHIFT` and `..._<FIELD>_MASK` pattern.
- Adjacent chunks define the missing beginning of VF8 and the remaining VF12 fields. Cross-chunk consumers need the whole generated header, not this range alone.

## Risks And Invariants

- Numeric fidelity is the core invariant. A changed bit position or mask can silently corrupt PCIe capability negotiation, error reporting, MSI/MSI-X routing, ATS/ARI behavior, or VF reset/control behavior.
- Shift and mask pairs must agree. For example, a field shifted at `0xc` should have a mask occupying bits starting at 12; mismatches compile cleanly but produce incorrect field extraction or writes.
- Repeated VF blocks must remain instance-consistent. VF9, VF10, and VF11 should preserve the same field names and mask values unless the hardware specification intentionally differs.
- Some macros intentionally describe reserved or zero-width-looking placeholders, such as `DEVICE_STATUS2__RESERVED__SHIFT` in complete VF blocks. Automated cleanup must not remove them without proving no token-pasted consumer references them.
- Full-width fields such as BARs, MSI masks, TLP header logs, and TLP prefix logs use `0xFFFFFFFFL`; treating them as signed values or narrowing them in downstream code can be risky on nonstandard integer paths.
- The chunk starts and ends in the middle of generated blocks. Local completeness checks will report missing partners for the VF8 opening context and for the VF12 continuation unless they account for neighboring chunks.
- Manual edits are high-risk because this is generated hardware ABI data. The safe source of truth is the generator or vendor register database, not hand-maintained fixes.

## Unresolved Cross-Chunk References

- Lines before 14607 contain the beginning of the VF8 block, including earlier standard PCI/PCIe, MSI/MSI-X, vendor-specific, and AER uncorrectable definitions plus the beginning of `PCIE_CORR_ERR_STATUS`.
- Lines after 17041 continue the VF12 block with `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, slot v2 fields, MSI/MSI-X fields, vendor-specific fields, AER fields, ATS fields, and ARI fields.
- Register offsets for all fields are outside this chunk and must be resolved from the corresponding NBIO 7.4 offset header.
- The actual code paths that read/write these fields are outside this generated header, so this chunk alone cannot prove which fields are actively used by the driver or firmware paths.
- The hardware generation source that explains why these VF blocks are duplicated and where the capability linked-list pointers resolve is not visible in this chunk.
