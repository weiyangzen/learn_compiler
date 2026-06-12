# Chunk Research: chunk_90fe2f593b11_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 12483-14945

## Scope

This chunk is part of a generated AMD NBIO 4.3.0 register shift/mask header. It contains C preprocessor macro definitions for PCIe/NBIO configuration-space bit fields, mostly as paired `__SHIFT` and `_MASK` constants. The slice contains 2,121 macro definitions: 1,068 shift macros and 1,053 mask macros.

The visible register families cover:

- The tail of `BIF_CFG_DEV0_EPF0_0_PCIE_PHY_16GT_ENH_CAP_LIST`, then 16 GT/s link capability/control/status, parity mismatch, and per-lane 16 GT/s equalization fields.
- EPF0 PCIe margining enhanced capability, port capability/status, and per-lane margining control/status fields for lanes 0-15.
- EPF0 VF resizable BAR enhanced capability and BAR1-BAR6 capability/control fields.
- EPF0 PCIe 32 GT/s enhanced capability, link capability/control/status, modified TS data, and per-lane 32 GT/s equalization fields.
- EPF0 AP and RTR enhanced capability data fields.
- Full start of the `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` address block, including EPF1 standard PCI config header fields, PMI, PCIe capability, MSI/MSI-X, vendor/device serial/AER, resizable BAR, power budget, DPA, secondary PCIe, ACS, PASID, multicast, LTR, ARI, SR-IOV, VF resizable BAR, and RTR fields.
- Start of the `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block through the first portion of EPF2 `DEVICE_CAP2`.

## APIs

The API surface is macro-only. Each register comment names a hardware register group, and each macro names a field within that register:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask after placement in the register value.

Consumers typically combine these with register access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`, together with the matching offset header `nbio_4_3_0_offset.h`. This chunk does not define register addresses; it defines only field layout.

Direct translation units including this header are visible in:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`

No callable functions, structs, enums, or inline helpers are introduced in this chunk.

## Control Flow

There is no runtime control flow in this range. The file is a declarative hardware register map. Compile-time behavior is limited to exposing macro constants to C files that include the header.

The only ordering logic is the generated register layout order:

- EPF0 capability blocks continue from the prior chunk.
- EPF1 begins at line 13181 with an address-block marker and proceeds in PCI configuration-space order.
- EPF2 begins at line 14580 and follows the same standard PCI/PCIe capability layout pattern as EPF1 until the chunk boundary interrupts `DEVICE_CAP2`.

## State

The chunk does not allocate or mutate software state. It describes hardware-visible state in PCIe configuration registers:

- Link state and equalization status for 16 GT/s and 32 GT/s operation.
- Per-lane equalization preset values and margining command/status payloads.
- PCI command/status bits that control memory, I/O, bus mastering, SERR, interrupt disable, and error reporting.
- Capability advertisement bits for PCIe features such as FLR, LTR, ARI, ACS, PASID, SR-IOV, MSI/MSI-X, AER, power budgeting, DPA, and resizable BARs.
- BAR and VF BAR sizing/control fields.

Macros for control registers can correspond to writable hardware state, while status/capability macros usually correspond to read-only or write-one-to-clear fields depending on the PCIe register semantics. The header itself does not encode access permissions.

## Dependencies

This chunk depends on the generated naming contract shared by AMD ASIC register headers:

- Matching register offsets are expected in `nbio_4_3_0_offset.h`.
- Default reset values, when needed, are expected in the corresponding `*_default.h` files rather than this `*_sh_mask.h` file.
- Field access relies on AMDGPU register helper macros that know how to use `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming.

The macro names are ASIC/version-specific. Similar or identical field layouts appear in other NBIO headers, but consumers must include the header matching the active ASIC register block to avoid mixing offsets and masks from different generations.

## Risks

- The chunk starts and ends inside register groups. Automated analysis or generated documentation that treats this slice as self-contained can miss adjacent field definitions.
- Because this is generated register metadata, manual edits would be risky: a one-bit shift or mask error can silently corrupt PCIe configuration access.
- Many EPF1 and EPF2 fields share standard PCIe names. Using the wrong endpoint-function prefix (`EPF0`, `EPF1`, `EPF2`) would target a different function's configuration register.
- Control fields such as command bits, link retraining/disable controls, SR-IOV controls, VF BAR controls, ACS/PASID/ARI controls, and DPA controls can affect enumeration, isolation, interrupt delivery, or link behavior if used incorrectly.
- Some error-status fields are likely write-one-to-clear by PCIe convention, but the header does not mark that semantic. Callers must rely on the PCIe spec, hardware docs, or existing driver patterns.
- Macro-only dependencies are compile-time fragile: duplicate register field names from another included ASIC header could cause redefinition conflicts if mismatched headers are combined.

## Unresolved Cross-Chunk References

- Lines 12481-12482, immediately before this chunk, contain the `BIF_CFG_DEV0_EPF0_0_PCIE_PHY_16GT_ENH_CAP_LIST` group comment and `CAP_ID__SHIFT`. This chunk begins with `CAP_VER__SHIFT`, so the full enhanced-capability list definition is split across chunks.
- Lines after 14945 complete `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP2` masks, including the remaining atomic, LTR, TPH, tag, OBFF, TLP prefix, emergency power reduction, and FRS masks. This chunk ends after `ATOMICOP_ROUTING_SUPPORTED_MASK`.
- The continuation after `DEVICE_CAP2` likely includes EPF2 `DEVICE_CNTL2`, `DEVICE_STATUS2`, link capability/control/status 2, and additional PCIe capability blocks, mirroring EPF1. Those are outside this slice.
- Offsets for all named registers are not in this chunk and must be resolved from `nbio_4_3_0_offset.h`.
- Runtime usage is indirect: the direct include sites are known, but no direct references to the sampled chunk macro names were found in `amdgpu` or `pm/swsmu` C sources during this pass. Some macros may be unused, reserved for debug paths, or consumed indirectly by generated/helper patterns outside this slice.
