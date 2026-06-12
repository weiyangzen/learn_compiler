# Chunk Research: chunk_10a86f9c2bd0_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 39404-41852

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It contains 2,136 `#define` constants and no functions, types, executable statements, or storage definitions. Its public API is the set of preprocessor symbols used by DRM/AMDGPU register access code to extract or compose bitfields in PCI/PCIe configuration-space registers.

The chunk starts in the tail of a previous register block at line 39404, covers a full `BIF_CFG_DEV1_EPF1_0` endpoint-function address block, then starts the `BIF_CFG_DEV2_RC0` root-complex block and stops mid-register at line 41852.

## APIs And Register Families

The API pattern is consistent:

- `...__FIELD__SHIFT` gives the bit offset for a hardware register field.
- `...__FIELD_MASK` gives the corresponding mask literal, commonly 8-, 16-, or 32-bit wide with an `L` suffix.
- Register block comments, such as `//BIF_CFG_DEV1_EPF1_0_DEVICE_CAP`, group related shift/mask pairs but are not machine-visible APIs.

Visible register families:

- Lines 39404-39434 finish `BIF_CFG_DEV1_EPF0_0` lane-15 margining/status and RTR data definitions from the previous chunk.
- Lines 39435-40589 define `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, exposed through `BIF_CFG_DEV1_EPF1_0_*`.
- Lines 40590-41852 define the beginning of `addressBlock: nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, exposed through `BIF_CFG_DEV2_RC0_*`.

Important `BIF_CFG_DEV1_EPF1_0` groups include:

- Standard PCI header fields: vendor/device ID, command/status, revision/class, BAR1-BAR6, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management capability fields: PM capability list, PM capability, and PM status/control.
- PCIe capability fields: device/link capability, control, and status, including PCIe Cap2/Link2 fields and link equalization status.
- MSI/MSI-X fields: capability list, MSI message control/address/data/mask/pending variants, and MSI-X table/PBA metadata.
- Vendor/SATA-specific fields: vendor capability list, SATA capability/index/data, and PCIe vendor-specific enhanced capability header/data.
- AER fields: uncorrectable/correctable error status, masks, severity, AER capability/control, header logs, and TLP prefix logs.
- BAR enhanced capability fields: BAR1-BAR6 capability/control pairs.
- Power budget and DPA fields: power budget data selection/data/capability and DPA capability/status/control/substate power allocation fields.
- Isolation/virtualization fields: ACS, PASID, ARI, SR-IOV, VF BARs, VF resizable BARs, and RTR data.

Important `BIF_CFG_DEV2_RC0` groups include:

- Standard bridge-style PCI header fields: vendor/device ID, command/status, class/header/BIST, base addresses, bus-number/latency, I/O and memory window base/limit registers, secondary status, ROM BAR, interrupt registers, bridge control, and extended bridge control.
- Power management and PCIe capability fields similar to the endpoint block, with root-complex additions for slot capability/control/status, root control/capability/status, and Slot2 fields.
- MSI and subsystem/MSI-map fields.
- PCIe vendor-specific, virtual channel, device serial number, AER, root error command/status/source ID, header logs, and TLP prefix logs.
- Secondary PCIe extended capability fields: Link Control 3, lane error status, and per-lane 8 GT/s equalization control for lanes 0-15.
- ACS and Data Link Feature capability/status/control fields.
- 16 GT/s PHY capability fields: enhanced capability list, link cap/control/status, parity mismatch status, and per-lane 16 GT/s equalization control for lanes 0-8, with lane 8 incomplete in this chunk.

## Control Flow

There is no runtime control flow. The only flow-like structure is the declaration order, which mirrors hardware register layout and PCI/PCIe capability ordering. Consumers impose behavior by combining these constants with register reads/writes, usually through AMDGPU bitfield helpers or direct mask/shift operations.

## State Model

The constants describe externally maintained hardware state in PCI/PCIe configuration-space registers:

- Endpoint state for `DEV1_EPF1_0`, including configuration header values, power management, PCIe link/device state, MSI/MSI-X state, AER logs, virtualization controls, and VF resource layout.
- Root-complex state for `DEV2_RC0`, including bridge windows, slot/root status, virtual channels, AER root error reporting, lane error/equalization state, ACS policy, Data Link Feature negotiation, and 16 GT/s PHY/equalization state.

These macros do not allocate or mutate state. Reads and writes elsewhere in the driver determine whether fields are read-only status, write-one-to-clear status, programmable control, or capability metadata.

## Dependencies

This chunk depends on naming and layout conventions shared with the rest of the generated ASIC register headers:

- Register address/offset definitions are not present here and are expected from the matching NBIO offset/header files.
- Consumers must include this header before using the `BIF_CFG_DEV1_EPF1_0_*` and `BIF_CFG_DEV2_RC0_*` bitfield names.
- The field semantics depend on PCI, PCIe, PCIe extended capability, AER, ACS, SR-IOV, DPA, Data Link Feature, and PHY/equalization specifications, plus AMD NBIO-specific generated register metadata.
- The endpoint/root-complex naming convention must stay aligned with sibling chunks for `DEV1_EPF0`, later `DEV2_RC0` definitions, and any corresponding address definitions.

## Risks

- The chunk begins mid-register: line 39404 is only `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL__LANE_15_MARGIN_PAYLOAD_MASK`; the matching comment and shift definitions are in the previous chunk. A standalone parser may misclassify this as an orphan define.
- The chunk ends mid-register: line 41852 defines only `BIF_CFG_DEV2_RC0_LANE_8_EQUALIZATION_CNTL_16GT__LANE_8_DSP_16GT_TX_PRESET__SHIFT`; the remaining lane 8 shift/mask definitions are in the next chunk.
- Because this is generated hardware metadata, manual edits are high risk. Wrong masks or shifts can silently corrupt register programming, especially for write-one-to-clear AER/status bits and capability/control fields.
- Many similarly named fields recur across endpoint/root-complex blocks and lanes. Regex-based consumers must match the full prefix, not just suffixes like `DEVICE_CNTL`, `LINK_STATUS`, or `LANE_0_EQUALIZATION_CNTL`.
- Some masks are full-width `0xFFFFFFFFL`; consumers must use unsigned-width-safe operations to avoid sign-extension or truncation issues on unusual host/compiler assumptions.

## Unresolved Cross-Chunk References

- Previous chunk: complete `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL` definitions preceding the first line here.
- Previous chunks: broader `DEV1_EPF0` address block and any earlier lane margining definitions needed to compare lane 15 patterns.
- Next chunk: remaining `BIF_CFG_DEV2_RC0_LANE_8_EQUALIZATION_CNTL_16GT` definitions and subsequent 16 GT/s lane equalization definitions.
- Other files/chunks: matching register offset/address definitions for every `BIF_CFG_DEV1_EPF1_0_*` and `BIF_CFG_DEV2_RC0_*` symbol.
- Driver call sites: actual read/write behavior, locking, and side effects are outside this header and must be resolved in consumers of these mask/shift macros.
