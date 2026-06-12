# Chunk Research: chunk_3de9ce021ac2_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 9858-12358

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bit fields, mostly under `BIF_CFG_*` register names. The range starts inside `BIF_CFG_DEV0_EPF4_COMMAND`, so the first field definitions for that register are in the previous chunk, and it ends inside `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS`, leaving the final status masks and following AER registers in the next chunk.

The content is data-only: no functions, structs, enums, inline helpers, or executable C statements are defined here. The visible blocks cover four endpoint/function groups:

- Tail of `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`: `BIF_CFG_DEV0_EPF4_*` from command/status through PCIe capabilities, MSI/MSI-X, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI.
- Complete `nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp`: `BIF_CFG_DEV2_EPF3_*` standard PCI header fields plus a smaller PCIe capability/AER/enhanced-capability surface.
- Complete `nbio_nbif0_bif_cfg_dev2_epf4_bifcfgdecp`: same shape as DEV2/EPF3, but for EPF4.
- Beginning of `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`: standard PCI header, power-management, PCIe device/link capability, MSI/MSI-X, vendor-specific enhanced capability, and the beginning of AER uncorrectable-error status.

## APIs And Data Defined

The public API surface is a set of macro constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These macros are used by register helper macros such as `REG_GET_FIELD()` and `REG_SET_FIELD()` to extract or update fields after consumers read a register selected by the matching NBIO offset header.

This requested range contains 2,127 visible `#define` lines. By endpoint/function prefix, the visible macro count is approximately:

- `BIF_CFG_DEV0_EPF4_*`: 1,027 defines. This block is nearly complete for EPF4 but begins after the initial `VENDOR_ID`, `DEVICE_ID`, and first `COMMAND` shift definitions.
- `BIF_CFG_DEV2_EPF3_*`: 436 defines. This block covers an entire generated address block for DEV2/EPF3.
- `BIF_CFG_DEV2_EPF4_*`: 436 defines. This block mirrors the DEV2/EPF3 layout for DEV2/EPF4.
- `BIF_CFG_DEV0_EPF5_*`: 228 defines through `PCIE_UNCORR_ERR_STATUS__UNCORR_INT_ERR_STATUS_MASK`, with the rest of that register outside the chunk.

Major register families and fields visible in the chunk include:

- PCI config header fields: vendor/device IDs, command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, interrupt disable, error reporting enables), status bits, revision/class codes, header/BIST, BARs, adapter/subsystem IDs, ROM base, capability pointer, and interrupt line/pin metadata.
- PCI power-management capability fields: capability list links, PM capability flags, `POWER_STATE`, `PME_EN`, `PME_STATUS`, data select/scale, B2/B3 support, bus power enable, and PM data fields.
- PCIe capability fields: capability version/type, device capability/control/status, link capability/status, Gen2-related device/link status, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, ten-bit tags, end-to-end TLP prefix support, FRS, and emergency power reduction fields.
- MSI/MSI-X fields: MSI capability list, message control, 32-bit and 64-bit message address/data fields, extended message data, mask/pending bits, MSI-X table size/function mask/enable, and MSI-X table/PBA BIR and offsets.
- PCIe enhanced capabilities: vendor-specific enhanced capability headers and scratch registers, AER enhanced capability headers, AER uncorrectable/correctable status/mask/severity fields, advanced error capability/control, header logs, and TLP prefix logs.
- PCIe BAR, power budget, DPA, ACS, PASID, and ARI enhanced capabilities: BAR aperture/control fields, power-budget data attributes, DPA substate/status/control and per-substate power allocations, ACS capability/control bits, PASID capability/control bits, and ARI capability/control fields.

## Control Flow

There is no runtime control flow in this chunk. All content is compile-time preprocessor data.

The indirect consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h` header.
2. Driver code selects a register address using `reg...` constants from the offset header and reads or writes it using helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, `RREG32_PCIE_PORT()`, and `WREG32_PCIE_PORT()`.
3. Field operations use the masks and shifts from this header through token-pasting helpers, for example `REG_SET_FIELD(value, REGISTER, FIELD, new_value)` or `REG_GET_FIELD(value, REGISTER, FIELD)`.
4. For this chunk's specific `BIF_CFG_DEV*` config-space macros, consumers need the matching register offsets and any indexed/PCIE-port access path for the relevant device/function. This chunk supplies only bit layout, not the access mechanism.

Because of that pattern, an incorrect shift/mask does not change C control flow directly, but it can cause the driver to test or update the wrong hardware bit and therefore alter PCIe capability, interrupt, power-management, MSI/MSI-X, AER, ACS/PASID/ARI, or BAR programming behavior.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe hardware register state owned by the NBIO PCIe/BIF configuration logic.

State described by the visible macros includes:

- PCI command/status state such as IO, memory, bus-mastering, interrupt disable, SERR/parity handling, and abort/error status bits.
- PCIe device/link state such as payload and request sizes, relaxed ordering, no-snoop, error enables, link speed/width/training, slot clock configuration, equalization status, and extended format/TLP prefix capability state.
- Power-management state for D-states, PME enable/status, bus power enable, power-budget reporting, and DPA substate allocation/status.
- Interrupt delivery state for MSI and MSI-X address/data/mask/pending/table/PBA fields.
- Error-reporting state for AER uncorrectable/correctable status, masks, severities, header logs, TLP prefix logs, ECRC control, and multiple-header recording.
- Isolation/virtualization-related capability state such as ACS controls, PASID enable/permissions, ARI forwarding/function groups, and atomic operation controls.

For generated headers like this, the exact macro names are part of the build-time API. Consumers generally depend on token-pasting rather than manually typing every `__SHIFT`/`_MASK` symbol.

## Dependencies

- The direct known C consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes this header and the matching offset header.
- The paired register address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk is incomplete without those `reg...` or `mm...` address constants.
- Generic AMDGPU register access and field helpers provide the functional dependency: `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` style macros/functions.
- Default reset values for similar `BIF_CFG_DEV*` registers appear in NBIO default headers such as `nbio_7_0_default.h`; those are separate generated data and are not defined in this chunk.
- Hardware semantics come from PCI/PCIe configuration-space and AMD NBIO/BIF register definitions. This generated header encodes field positions but not policy for when a field should be read, written, masked, or treated as write-1-to-clear.

## Risks And Invariants

- The highest-risk invariant is exact generated bit layout. Changing a shift or mask can silently make consumers read or write the wrong bit in a PCIe configuration register.
- Shift and mask pairs must remain consistent. For a single-bit field, `MASK` should equal `1 << SHIFT`; for multi-bit fields, the mask width must match the hardware field width. The file does not enforce this mechanically.
- This chunk starts mid-register. `BIF_CFG_DEV0_EPF4_COMMAND__IO_ACCESS_EN__SHIFT`, `MEM_ACCESS_EN__SHIFT`, and `BUS_MASTER_EN__SHIFT` are in the previous chunk, while their masks are visible here. Chunk-local completeness checks must account for that boundary.
- This chunk ends mid-register. `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS` has additional masks after line 12358, and `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_MASK` starts immediately after. Chunk-local checks will falsely flag incomplete AER status coverage unless they account for the next chunk.
- DEV2/EPF3 and DEV2/EPF4 are very similar generated blocks. Copy/paste or generator drift between them can compile successfully while targeting the wrong endpoint function or omitting function-specific fields.
- DEV0/EPF4 and DEV0/EPF5 include a richer PCIe capability surface than DEV2/EPF3/EPF4 in this range, including Gen2 device/link fields and more complete AER masks/severities. Consumers should not assume every endpoint/function exposes identical symbols.
- AER status fields may have hardware-specific clear semantics. The header only defines positions; write policy must be verified in the driver or hardware specification before using masks to clear errors.
- The `L` suffix on masks makes them C long constants. This is consistent with generated AMD headers, but code should continue to store/manipulate these fields in appropriately sized unsigned register values.

## Unresolved Cross-Chunk References

- Lines before 9858 contain the start of `BIF_CFG_DEV0_EPF4_COMMAND` and earlier DEV0/EPF4 `VENDOR_ID` and `DEVICE_ID` definitions.
- Lines after 12358 contain the remaining `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS` masks, followed by EPF5 AER uncorrectable mask/severity, correctable error, header log, TLP prefix log, BAR, power budget, DPA, ACS, PASID, ARI, and later NBIO mask definitions.
- The offset header is required to map these field definitions to actual register addresses; this chunk only gives bit positions.
- Actual read/write call sites for most of these exact `BIF_CFG_DEV*` fields were not visible in this chunk. The chunk shows the macro API, while policy-level uses live in NBIO/PCIe driver code or may be reserved for generated-table consumers.
- The generator/source database for NBIO 7.7.0 register descriptions is not present in the chunk, so field omissions, repeated block shapes, and endpoint-specific differences must be validated against generated-source inputs or adjacent chunks.
