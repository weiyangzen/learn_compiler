# Chunk Research: chunk_1fa9a1b6bea5_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 36679-39110

## Scope

This chunk is a generated C preprocessor register-field mask slice for NBIO 7.4 BIF PCIe configuration space. It contains no executable functions, structs, enums, or inline helpers. Its exported API surface is the set of `#define` constants named as:

`<REGISTER_NAME>__<FIELD_NAME>__SHIFT` and `<REGISTER_NAME>__<FIELD_NAME>_MASK`

The constants describe bit positions and bit masks used by other AMDGPU/NBIO code when packing, unpacking, or testing PCI/PCIe configuration registers for SR-IOV virtual functions. This chunk begins inside the previous VF7 address block, contains complete VF8, VF9, and VF10 field-mask blocks, and ends partway through VF11.

## Address Blocks And Register Families

### VF7 Tail: ATS and ARI Completion

Lines 36679-36713 finish the `BIF_CFG_DEV0_EPF0_VF7_0` block that started before this chunk. The visible registers are:

- `PCIE_ATS_ENH_CAP_LIST` tail masks for `CAP_VER` and `NEXT_PTR`.
- `PCIE_ATS_CAP` fields: invalidate queue depth, page-aligned request support, and global invalidate support.
- `PCIE_ATS_CNTL` fields: STU and ATC enable.
- `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL` fields: enhanced capability metadata, MFVC/ACS function-group capability/enables, next function number, and ARI function group.

The chunk does not include the start of the VF7 block or the VF7 base PCIe capability/AER/MSI register definitions, so any full VF7 inventory must merge this with the previous chunk.

### VF8 Complete Block

Lines 36716-37397 define the complete address block:

`nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp`

This block exposes field shifts and masks for `BIF_CFG_DEV0_EPF0_VF8_0_*` registers:

- Standard PCI configuration identity and header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI/MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, `MSI_MSG_DATA`, `MSI_MASK`, 64-bit variants, pending bits, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`.
- ATS and ARI extended capability fields: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

Representative control/state fields in this block include `COMMAND` enable bits for I/O, memory, bus mastering, SERR, and interrupt disable; `DEVICE_CNTL` error-reporting and payload/read-request controls; `LINK_CNTL` power-management, retrain, clock, width, and bandwidth interrupt controls; `DEVICE_CNTL2` completion-timeout, ARI forwarding, atomic operation, IDO, LTR, emergency power reduction, 10-bit tag, OBFF, and TLP-prefix blocking controls; and AER status/mask/severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic op egress blocked, and TLP-prefix blocked events.

### VF9 Complete Block

Lines 37400-38081 define the complete address block:

`nbio_nbif0_bif_cfg_dev0_epf0_vf9_bifcfgdecp`

The VF9 block mirrors the VF8 register-family layout with the prefix `BIF_CFG_DEV0_EPF0_VF9_0_*`. It contains the same categories: standard PCI identity/header/BAR fields, PCIe capability and link control/status fields, MSI/MSI-X fields, vendor-specific extended capability fields, AER status/mask/severity/logging fields, and ATS/ARI fields.

The bit layouts are visibly repeated from VF8 for the covered fields. For example, `DEVICE_CNTL2` keeps `CPL_TIMEOUT_VALUE` at bits 3:0, `ARI_FORWARDING_EN` at bit 5, `ATOMICOP_REQUEST_EN` at bit 6, `OBFF_EN` under mask `0x6000L`, and `END_END_TLP_PREFIX_BLOCKING` at bit 15. `LINK_CNTL2` retains target link speed, compliance-entry, autonomous speed disable, selectable deemphasis, transmit margin, modified compliance, compliance SOS, and compliance deemphasis fields. AER uncorrectable status/mask/severity fields retain the bit positions from bits 4, 5, 12-25.

### VF10 Complete Block

Lines 38084-38765 define the complete address block:

`nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`

The VF10 block mirrors the VF8 and VF9 layout with the prefix `BIF_CFG_DEV0_EPF0_VF10_0_*`. It contains the same standard PCI configuration, PCIe capability, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI field-mask families.

The visible masks and shifts follow the same pattern as VF8/VF9. Notable full-width or offset-bearing fields include BAR and ROM base-address masks at `0xFFFFFFFFL`, MSI low address shifted by 2 with mask `0xFFFFFFFCL`, MSI-X table/PBA BIR fields in bits 2:0 and offset fields under `0xFFFFFFF8L`, PCIe enhanced capability `CAP_ID`/`CAP_VER`/`NEXT_PTR` fields under `0x0000FFFFL`, `0x000F0000L`, and `0xFFF00000L`, and AER header/TLP-prefix log DWORD masks at `0xFFFFFFFFL`.

### VF11 Partial Block

Lines 38768-39110 begin the address block:

`nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp`

The chunk includes the VF11 standard PCI configuration fields and the early PCIe capability fields through the first four `LINK_CNTL2` masks:

- Identity/header/BAR fields from `VENDOR_ID` through `INTERRUPT_PIN`.
- PCIe capability fields through `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, and the beginning of `LINK_CNTL2`.
- The last in-range define is `BIF_CFG_DEV0_EPF0_VF11_0_LINK_CNTL2__SELECTABLE_DEEMPHASIS_MASK`.

The remainder of `VF11_0_LINK_CNTL2` and later VF11 capability families are outside this chunk. Immediately following lines outside this chunk continue with `XMIT_MARGIN_MASK`, `ENTER_MOD_COMPLIANCE_MASK`, `COMPLIANCE_SOS_MASK`, and `COMPLIANCE_DEEMPHASIS_MASK`, then proceed into `LINK_STATUS2` and later sections. A full VF11 analysis requires the next chunk.

## APIs

The API is compile-time macro constants only:

- `*_SHIFT` constants provide the least-significant bit offset for a named register field.
- `*_MASK` constants provide the bit mask for the field in the register value.
- Register names encode the PCI function/VF instance, for example `BIF_CFG_DEV0_EPF0_VF8_0_DEVICE_CNTL2`.
- Field names encode PCI/PCIe concepts directly, such as `BUS_MASTER_EN`, `MAX_PAYLOAD_SIZE`, `CURRENT_LINK_SPEED`, `MSIX_TABLE_OFFSET`, `DLP_ERR_STATUS`, `ATC_ENABLE`, or `ARI_FUNCTION_GROUP`.

There are no accessor functions in this chunk. Consumers are expected to combine these constants with register read/write helpers defined elsewhere, commonly using idioms such as `(value & FIELD_MASK) >> FIELD_SHIFT` or `(field << FIELD_SHIFT) & FIELD_MASK`.

## Control Flow

There is no runtime control flow. The only ordering is declarative:

1. The chunk finishes VF7 ATS/ARI definitions.
2. It declares a complete, repeated register-field map for VF8.
3. It declares the same map for VF9.
4. It declares the same map for VF10.
5. It begins the VF11 map and stops mid-register at `LINK_CNTL2`.

The declarative ordering follows PCI configuration-space organization: standard PCI header fields first, then PCIe capability fields, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI. This ordering matters for generated header review and diffing, but the preprocessor does not impose runtime sequencing.

## State Model

The macros describe hardware register state but do not store state themselves. The visible state categories are:

- Device identity and classification: vendor/device IDs, revision, programming interface, subclass, base class, adapter/subsystem IDs.
- PCI command/status state: access enables, bus-mastering, parity/SERR handling, interrupt disable, readiness, interrupt status, capability-list presence, abort/error flags, and parity detection.
- Resource mapping state: BARs, ROM base address, MSI-X table/PBA BIR and offsets.
- PCIe device/link capabilities and controls: payload sizing, read request sizing, FLR initiation, link speed/width, power-management support/control, retraining, clock configuration, equalization status, compliance mode, de-emphasis, and autonomous link behavior.
- Interrupt state: MSI enable/multiple-message controls, MSI address/data/mask/pending values, MSI-X function mask/enable/table/PBA fields.
- Error-reporting state: AER uncorrectable/correctable status, masking, severity, ECRC generation/checking, first-error pointer, header logs, and TLP-prefix logs.
- Address translation and routing state: ATS queue depth/STU/ATC enable and ARI capability/control fields.

Because these are per-VF definitions, the same logical state shape is replicated under separate `VF8`, `VF9`, `VF10`, and `VF11` macro prefixes. The actual values are read from or written to device configuration registers by code outside this header.

## Dependencies

This chunk depends on standard C preprocessing only. It does not include other headers or reference types/functions directly.

Practical dependencies are external to this chunk:

- Register address definitions for the same `BIF_CFG_DEV0_EPF0_VF*_0_*` registers are expected in companion NBIO 7.4 register offset headers, not in this mask header slice.
- Consumers must know the register access path for AMD NBIO/BIF PCIe configuration space and use these masks against values returned by those accessors.
- Correct interpretation depends on PCI/PCIe, AER, MSI/MSI-X, ATS, and ARI register semantics. The names match those protocol concepts but the protocol behavior is not implemented here.
- Neighbor chunks provide missing context for VF7 before line 36679 and VF11 after line 39110.

## Risks And Review Notes

- The file is generated-looking and highly repetitive. Manual edits are risky because a single copied prefix, field name, shift, or mask typo would silently corrupt bitfield extraction for one VF while leaving other VFs correct.
- The chunk boundary cuts through two logical units: it starts after the VF7 ATS enhanced-capability shifts and ends before all VF11 `LINK_CNTL2` masks are present. Any merged documentation or validation should avoid treating this chunk as a complete VF7 or VF11 inventory.
- Field names ending in `_MASK` appear both as field names and as macro suffixes, for example `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK__SHIFT` and `...__DLP_ERR_MASK_MASK`. This is awkward but intentional in generated register headers; tooling that tokenizes by suffix must distinguish register/field naming from the final `__SHIFT` or `_MASK` role.
- Some masks cover reserved or unused fields, such as `DEVICE_STATUS2__RESERVED_MASK` and slot capability/control/status2 reserved masks. Consumers should avoid assuming reserved masks are writable feature controls.
- Full-width masks use `0xFFFFFFFFL`. On unusual C environments where `long` width differs, this could affect diagnostics or type promotion, although Linux builds target environments where these generated constants are conventional.
- The repeated VF8/VF9/VF10 layouts suggest invariants that can be diff-checked mechanically; however, this chunk alone cannot prove VF0-VF7 or later VF11+ consistency.

## Unresolved Cross-Chunk References

- VF7 is incomplete in this chunk. Its standard PCI/PCIe/MSI/AER definitions and the first fields of `PCIE_ATS_ENH_CAP_LIST` precede line 36679.
- VF11 is incomplete in this chunk. Lines after 39110 continue the remainder of `BIF_CFG_DEV0_EPF0_VF11_0_LINK_CNTL2` and likely continue with `LINK_STATUS2`, slot, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions matching prior VF blocks.
- The register address macros corresponding to these shift/mask macros are not visible in this file slice; any user of these masks must resolve register offsets from companion headers or other chunks.
- No runtime call sites are visible here, so specific AMDGPU code paths that read/write these fields cannot be identified from this chunk alone.
