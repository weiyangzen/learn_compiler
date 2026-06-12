# Chunk Research: chunk_eb5e6580cee2_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 9754-12203

## Scope

This chunk is a generated AMD NBIO 6.1 shift/mask header segment. It contains C preprocessor constants only: 2,130 `#define` lines, balanced as 1,065 `__SHIFT` macros and 1,065 `_MASK` macros, plus register/address-block comments. There are no functions, structs, enums, runtime branches, loops, storage objects, or direct MMIO accesses in this range.

The macro namespace describes BIF PCI configuration-space fields for SR-IOV virtual functions using names of the form `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`.

The range starts at the final visible mask for `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2`, covers the rest of VF5, complete generated blocks for VF6, VF7, and VF8, then begins VF9 through `BIF_CFG_DEV0_EPF0_VF9_0_PCIE_CAP`. It ends after the `PCIE_CAP` masks, before VF9's later device/link capability fields.

## APIs And Register Blocks

### VF5 Tail

Lines 9754-10100 finish the visible `VF5_0` block:

- `DEVICE_CNTL2` tail: only `END_END_TLP_PREFIX_BLOCKING_MASK` is inside this range; the comment, shifts, and earlier masks are in the previous chunk.
- PCIe Gen2 status and link controls: `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot capability/control/status registers.
- MSI/MSI-X capability fields: capability-list headers, MSI enable/multiple-message/64-bit/per-vector-mask fields, message address/data registers, mask/pending registers, MSI-X table size, function mask, enable bit, table pointer, and PBA pointer.
- Vendor-specific extended capability fields: enhanced-capability header, vendor-specific header, and two full-width scratch registers.
- Advanced Error Reporting fields: AER enhanced-capability header, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- ATS and ARI extended capabilities: capability-list headers, ATS queue depth/page-aligned/global-invalidate support, ATS control `STU` and `ATC_ENABLE`, ARI capability bits, ARI next-function number, and ARI control/function-group fields.

### VF6, VF7, And VF8 Complete Blocks

Lines 10109-12066 define complete repeated virtual-function blocks under these address-block comments:

- `nbio_nbif_bif_cfg_dev0_epf0_vf6_bifcfgdecp`
- `nbio_nbif_bif_cfg_dev0_epf0_vf7_bifcfgdecp`
- `nbio_nbif_bif_cfg_dev0_epf0_vf8_bifcfgdecp`

Each block exports the same register-field API:

- Basic PCI configuration header: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capability registers: MSI and MSI-X list/control, MSI message address/data/mask/pending registers for 32-bit and 64-bit layouts, MSI-X table pointer, and MSI-X PBA pointer.
- Vendor-specific and AER registers: vendor-specific enhanced capability, vendor-specific header/scratch registers, AER capability header, uncorrectable/correctable error status and masks, uncorrectable severity, AER capability/control, header logs, and TLP prefix logs.
- Translation and function-routing registers: ATS capability/control and ARI capability/control.

The repeated VF6/VF7/VF8 layouts are structurally identical in this chunk; only the `VF6`, `VF7`, or `VF8` namespace changes.

### VF9 Start

Lines 12071-12203 begin the next address block, `nbio_nbif_bif_cfg_dev0_epf0_vf9_bifcfgdecp`. The visible portion includes:

- Basic identity and PCI header fields from `VENDOR_ID` through `INTERRUPT_PIN`.
- PCI command/status fields for I/O, memory, bus mastering, SERR, interrupt disable, capability-list presence, target/master aborts, system error, and parity reporting.
- BAR-style full-width base address fields `BASE_ADDR_1` through `BASE_ADDR_6`, ROM base address, subsystem adapter ID fields, and capability pointer.
- The PCIe capability-list header and `PCIE_CAP` fields: version, device type, slot implemented, and interrupt message number.

VF9 continues after this chunk with `DEVICE_CAP` and later PCIe capability, MSI/MSI-X, AER, ATS, and ARI fields.

## Control Flow

There is no executable control flow in this header chunk. The practical flow is compile-time token expansion:

1. An AMDGPU/NBIO implementation includes `nbio_6_1_sh_mask.h` together with the matching offset/default headers.
2. Register helper macros or hand-written code choose a generated register name such as `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_ATS_CNTL`.
3. Token-pasted field helpers resolve the corresponding `__SHIFT` and `_MASK` constants from this file.
4. Runtime code uses those constants to compose, update, or decode hardware register bitfields while performing PCI config/NBIO register access elsewhere.

The ordering in this chunk follows hardware register-map order, not software execution order. It models PCI configuration header space, PCIe capabilities, MSI/MSI-X, vendor-specific capability space, Advanced Error Reporting, ATS, and ARI as repeated per-VF register families.

## State Represented

The macros are immutable compile-time constants. The mutable state they describe lives in NBIO/BIF hardware registers:

- PCI configuration state: vendor/device IDs, command enables, interrupt disable, class and revision bytes, header type, BIST, BARs, ROM BAR, subsystem IDs, capability pointer, and interrupt routing bytes.
- PCI/PCIe status state: legacy PCI error bits, interrupt status, PCIe device error status, pending transactions, current link speed/width, link training, data-link active, bandwidth-management status, equalization phases, and link equalization request.
- PCIe capability/control state: max payload/read request sizes, relaxed ordering, extended tag, no-snoop, FLR initiation, completion timeout configuration, ARI forwarding, atomic-op controls, ID-based ordering, LTR, OBFF, TLP prefix blocking, link retraining/compliance, common clock, and deemphasis settings.
- Interrupt state: MSI enablement, multiple-message capability/enable, 64-bit support, per-vector masking capability, message address/data, mask and pending bits, MSI-X table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.
- Error-reporting state: AER uncorrectable status/mask/severity, correctable status/mask, first-error pointer, ECRC generation/check capability and enables, multiple-header recording controls, header log words, and TLP prefix log words.
- Translation and function-routing state: ATS invalidate queue depth, page-aligned requests, global invalidate support, ATS STU, ATC enable, ARI next-function number, ARI MFVC/ACS function-group capabilities, enables, and selected function group.

## Dependencies And Integration

- The actual register offsets are outside this chunk and are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`. Default reset values are supplied by `nbio_6_1_default.h`.
- Direct include users visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and Vega power-management aggregate headers such as `vega10_inc.h` and `vega12_inc.h`.
- Runtime behavior depends on AMDGPU register helpers and PCI/NBIO access paths; this header only provides numeric field positions and masks.
- The VF blocks must stay synchronized across the offset, shift/mask, and default headers. For example, `cfgBIF_CFG_DEV0_EPF0_VF6_0_DEVICE_CNTL` and `cfgBIF_CFG_DEV0_EPF0_VF8_0_PCIE_ATS_CNTL` offsets exist in the companion offset header, while this chunk provides their bitfield layout.
- Similar-looking VF field families exist in other NBIO generation headers, but these values are the NBIO 6.1 hardware contract and should not be substituted with another ASIC generation's macros.

## Risks And Invariants

- Numeric fidelity is the main invariant. An incorrect shift or mask can compile cleanly while reading, clearing, or programming the wrong hardware bit.
- Shift/mask pairs must remain aligned by exact register and field names. Some generated names intentionally produce doubled words such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` or `MSIX_MSG_CNTL__MSIX_FUNC_MASK_MASK`; tooling must preserve them.
- The chunk starts and ends on register-family boundaries that are incomplete for VF5 and VF9. Whole-register or whole-VF validation must include adjacent chunks.
- Many fields are status, enable, clear, mask, severity, or control bits with hardware semantics not represented here, such as sticky status, write-one-to-clear, self-clearing controls, or sequencing requirements.
- Full-width and high-bit masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L` should be handled as unsigned 32-bit register values by consumers.
- PCIe AER, MSI/MSI-X, ATS, ARI, FLR, atomic-operation, and link-control fields can affect interrupt delivery, DMA translation, virtual-function isolation, and link stability. Incorrect use can cause device or virtualization failures that are not caught by C type checking.
- The repeated VF6/VF7/VF8 blocks are copy/generation sensitive. Drift in one VF namespace could affect only one virtual function and be difficult to detect in generic SR-IOV paths.

## Unresolved Cross-Chunk References

- The previous chunk contains the `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2` comment, all of its shift definitions, and the earlier masks. This range includes only its final `END_END_TLP_PREFIX_BLOCKING_MASK`.
- The previous chunk also contains VF5's basic PCI header, PCIe capability, device/link control, and `DEVICE_CAP2` definitions needed for a complete VF5 block.
- The next chunk contains the continuation of VF9 beginning with `BIF_CFG_DEV0_EPF0_VF9_0_DEVICE_CAP` and the rest of VF9's PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI registers.
- Cross-file validation against `nbio_6_1_offset.h` and `nbio_6_1_default.h` is outside this line range.
- Runtime access ordering, side effects, and SR-IOV policy decisions must be resolved in AMDGPU/NBIO implementation files that include this header.
