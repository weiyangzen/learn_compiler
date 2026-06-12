# Chunk Research: chunk_b98cd954c8e0_0057

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 136127-138578

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, includes, executable statements, or include-guard boundaries are visible in this range.

The range contains 2,108 `#define` entries and 340 register/address-block comment markers. The visible generated API shape is:

- `REGISTER__FIELD__SHIFT` for a field's low bit position.
- `REGISTER__FIELD_MASK` for the field's packed bit mask.

The chunk begins in the middle of `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE` and ends in the middle of `BIF_CFG_DEV0_EPF3_1_PCIE_UNCORR_ERR_SEVERITY`, so both boundaries depend on adjacent chunks for complete register definitions.

## APIs And Data Defined

The public surface is the macro namespace consumed by AMDGPU/NBIO PCIe configuration code and any generated register helpers. The major visible register families are:

- Tail of `BIF_CFG_DEV0_EPF1_1` GPU IOV vendor-specific capability fields: interrupt enable/status bits for GFX, UVD, UVD1, VCE, and HVVM mailbox events; PF FLR reset control; HVVM mailbox DW0-DW2 fields; GPU IOV context, total framebuffer, offsets, region, and P2P-over-XGMI enable fields.
- Per-VF framebuffer allocation fields for `VF0_FB` through `VF30_FB`, each carrying `OFFSET` and `SIZE` field masks/shifts.
- Scheduler data-word registers for `UVDSCH_DW0` through `DW8`, `VCESCH_DW0` through `DW8`, `GFXSCH_DW0` through `DW8`, and `UVD1SCH_DW0` through `DW8`; these are full 32-bit scheduler payload fields.
- The `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` block, defining standard PCI/PCIe endpoint-function config fields for `BIF_CFG_DEV0_EPF2_1`: vendor/device IDs, command/status, class/revision/header/BIST, BARs, ROM, capability pointer, interrupts, vendor capability, adapter ID, power-management capability/status, USB legacy-related fields, base PCIe capability registers, device/link capability/control/status registers, MSI/MSI-X capability fields, vendor-specific scratch fields, AER status/mask/severity/capability/header logs/prefix logs, BAR enhanced capability fields, power-budgeting, dynamic power allocation, ACS, PASID, ARI, TPH requester capability/control, and `TPH_ST_TABLE_0` through `TPH_ST_TABLE_63`.
- The `addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` block, beginning the equivalent `BIF_CFG_DEV0_EPF3_1` endpoint-function config field set. This chunk covers EPF3 standard config header fields, power management, PCIe device/link capability fields, MSI/MSI-X, vendor-specific capability fields, and AER uncorrectable error status/mask plus the first part of uncorrectable error severity.

Several register groups intentionally repeat with numeric suffixes for VF index, scheduler data word, BAR number, TPH steering-table entry, or endpoint function. Those suffixes are part of the API contract because downstream code may reference exact macro names or build them through generated tables.

## Control Flow

There is no runtime control flow in this chunk. All behavior is indirect through macro expansion in consumers.

Typical consuming flow:

1. A C file includes the matching NBIO 7.2.0 offset header for register addresses and this shift/mask header for field layout.
2. Driver code reads a PCIe config/MMIO register or builds a value for write.
3. The relevant `__SHIFT` and `_MASK` macros are used to isolate, encode, clear, or test individual bits.

The visible fields can influence downstream control flow in PCIe enumeration, SR-IOV/GPU IOV setup, virtual-function framebuffer partitioning, mailbox handshakes, interrupt routing, reset handling, MSI/MSI-X setup, error reporting, BAR management, ACS/PASID/ARI/TPH negotiation, and power-management decisions. None of those algorithms are implemented in this header.

## State And Data Effects

This file slice defines no mutable software state and performs no IO. The represented state is hardware configuration state:

- GPU IOV interrupt enable/status and reset-control bits describe virtualization events and PF reset requests.
- HVVM mailbox and mailbox-status fields describe PF/VF message payload, valid, ack, transmit-ack, and receive-valid state across VF0-VF30 plus PF-related bits in DW2.
- GPU IOV framebuffer fields describe total framebuffer, per-VF offsets, and per-VF sizes.
- Scheduler DW registers expose opaque 32-bit scheduling payloads for UVD, UVD1, VCE, and GFX partitions.
- EPF2/EPF3 PCIe config fields describe standard endpoint identity, command/status, BARs, power management, link/device capability and control, MSI/MSI-X tables, AER status/mask/severity/log state, enhanced BAR capability, DPA, ACS, PASID, ARI, and TPH requester tables.

Incorrect values here would not corrupt memory locally, but they can cause consumers to program or decode the wrong hardware bits. That can silently change interrupt enables, mailbox state, VF memory partitioning, PCIe link behavior, error masking/severity, or capability negotiation.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_sh_mask.h`; this is the direct NBIO 7.2.0 C consumer found in the inspected tree.
- The matching address/offset definitions live outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. This shift/mask slice cannot be used to access hardware without those register address constants.
- Consumers depend on AMDGPU register-access helpers and generated register naming conventions that pair `cfgBIF_CFG_DEV0_EPF*_1_*` address symbols with these field layout macros.
- Hardware semantics come from AMD NBIO/PCIe/SR-IOV specifications or the generated register database. This header does not encode legal enum values, reset values, access width, write-one-to-clear behavior, lock ordering, polling rules, or firmware ownership.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any changed shift or mask can compile cleanly while targeting the wrong PCIe, GPU IOV, mailbox, MSI, or AER bit.
- Macro spelling is API. Endpoint-function suffixes (`EPF1_1`, `EPF2_1`, `EPF3_1`), VF numbers, BAR numbers, scheduler DW numbers, and TPH table indices must remain exact.
- Parallel status/mask/severity families are easy to confuse. `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, and `PCIE_UNCORR_ERR_SEVERITY` carry similar field names but have distinct hardware effects.
- Some generated names legitimately end in `_MASK_MASK` when both the register/field name and generated suffix contain `MASK`; this is expected and should not be "cleaned up" manually.
- Full-register fields such as scheduler DW payloads, MSI masks/pending bits, header logs, prefix logs, and scratch registers must not be treated as narrow bitfields by consumers.
- The chunk includes repeated EPF2 and EPF3 layouts. Copy/paste or generation drift affecting only one endpoint function can create hard-to-spot asymmetry.
- Manual edits risk divergence from the authoritative ASIC register source and from the companion offset header.

## Unresolved Cross-Chunk References

- The start boundary is mid-register. Lines before 136127 contain the `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE` comment and earlier GFX/UVD/UVD1/VCE shift definitions through `VCE_CMD_COMPLETE_INTR_EN`.
- Earlier chunks define the preceding `EPF1_1` PCIe/SR-IOV/VF resize-BAR fields and the GPU IOV capability/header/SR-IOV shadow registers that lead into this chunk.
- The chunk ends mid-register at `BIF_CFG_DEV0_EPF3_1_PCIE_UNCORR_ERR_SEVERITY`. Lines after 138578 provide the remaining severity shift definitions for TLP-prefix and poisoned-TLP egress fields, all corresponding severity masks, and then continue into EPF3 correctable error status/mask.
- Runtime call sites that decide when to program GPU IOV, HVVM mailbox, per-VF framebuffer, AER, ACS, PASID, ARI, DPA, or TPH fields are outside this source range. This chunk only proves that the field macros are available to consumers.
- Absolute offsets, access paths, and any per-field access restrictions must be resolved from `nbio_7_2_0_offset.h`, generated register metadata, and the NBIO 7.2.0 hardware documentation.
