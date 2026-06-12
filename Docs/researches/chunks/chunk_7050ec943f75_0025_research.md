# Chunk Research: chunk_7050ec943f75_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 59037-61447

## Scope Summary

This chunk is a generated AMD NBIO 7.0 register bitfield-mask header segment. It contains only C preprocessor definitions and register-block comments; there are no functions, types, variables, includes, inline helpers, or executable branches in this line range.

The visible definitions cover the tail of the `BIFPLR3_1` PCIe configuration/register mask set and the beginning/middle of the `BIFPLR4_1` set. Each field normally appears as a pair of compile-time constants:

- `REGISTER__FIELD__SHIFT`, giving the bit offset.
- `REGISTER__FIELD_MASK`, giving the already-positioned mask.

These macros are part of the driver-facing register API used by AMDGPU code when extracting or updating hardware register fields through helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`.

## APIs and Macro Surface

The chunk exports preprocessor constants for PCI/PCIe configuration-space and enhanced-capability registers. Major visible groups are:

- `BIFPLR3_1_DEVICE_CNTL2` tail at the chunk start, including completion timeout, ARI, AtomicOp, IDO, LTR, OBFF, and end-to-end TLP prefix blocking fields. The first lines are a continuation from the previous chunk.
- `BIFPLR3_1_LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`, exposing supported link speeds, compliance controls, autonomous speed disable, de-emphasis, and equalization status bits.
- `BIFPLR3_1_MSI_*`, `SSID_*`, and `MSI_MAP_*`, exposing MSI capability list, message address/data, subsystem IDs, and MSI mapping fields.
- `BIFPLR3_1_PCIE_VENDOR_SPECIFIC*`, `PCIE_VC*`, and `PCIE_PORT_VC*`, covering vendor-specific enhanced capabilities and virtual-channel resource capability/control/status fields for VC0 and VC1.
- `BIFPLR3_1_PCIE_ADV_ERR_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_HDR_LOG*`, `PCIE_ROOT_ERR_*`, `PCIE_ERR_SRC_ID`, and `PCIE_TLP_PREFIX_LOG*`, covering Advanced Error Reporting status, masks, severity, header logs, root error command/status, source IDs, and TLP prefix logs.
- `BIFPLR3_1_PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and per-lane `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`, exposing PCIe link equalization and preset/hint fields.
- `BIFPLR3_1_PCIE_ACS_*`, exposing Access Control Services capability/control fields such as source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, and completion redirect validation.
- `BIFPLR3_1_PCIE_MC_*`, exposing multicast capability/control/address/receive/block/overlay BAR fields.
- `BIFPLR3_1_PCIE_L1_PM_SUB_*`, exposing L1 PM substates capability and controls, including ASPM L1.1/L1.2, PCI-PM L1.1/L1.2, common-mode restore time, T_POWER_ON scale/value, and enable thresholds.
- `BIFPLR3_1_PCIE_DPC_*` and `BIFPLR3_1_PCIE_RP_PIO_*`, exposing Downstream Port Containment capability/control/status/error-source fields and Root Port PIO status/mask/severity/system-error/exception/header-log/prefix-log fields.
- `BIFPLR3_1_PCIE_ESM_*`, exposing an ESM vendor capability list/header/status/control plus large capability bitmaps (`PCIE_ESM_CAP_1` through `CAP_7`) for many data-rate support points from `ESM_8P0G` through `ESM_28P0G`.
- New address block marker at line 60402: `nbio_pcie0_bifplr4_cfgdecp`.
- `BIFPLR4_1_*` PCI bridge configuration-space masks from vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bus numbering, I/O and memory window registers, interrupt/bridge control, PM capability, PCIe capability/device/link/slot/root capability and control/status registers, device/link second-generation capability/control/status, MSI/SSID/MSI-map, vendor-specific and virtual-channel capabilities, device serial number, and AER fields.
- `BIFPLR4_1_PCIE_LANE_0_EQUALIZATION_CNTL` through the beginning of `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`; the chunk ends before the lane 10 block is complete.

The macro naming is the contract. Consumers construct field helper arguments from the register and field names; changing names, masks, or shifts would break compile-time field manipulation even though this header has no callable API.

## Control Flow

There is no runtime control flow in this chunk. The only processing is compile-time C preprocessing:

- The preprocessor publishes numeric constants to C compilation units that include this register header, directly or through aggregate AMDGPU ASIC headers.
- Runtime behavior emerges only in external driver code that reads or writes registers and uses these constants to extract, set, clear, or test fields.
- The sequence of definitions is structurally ordered by PCI/PCIe configuration layout and generated address blocks, not by callable execution order.

The visible "flow" across the data is register-layout progression: `BIFPLR3_1` capability and enhanced-capability masks are completed first, then the file switches to the `BIFPLR4_1` address block and repeats a similar PCI/PCIe register map for another logical port/function.

## State Represented

The chunk does not allocate or mutate software state. It represents hardware state schemas:

- PCI command/status state, bridge windows, bus numbers, class/revision IDs, interrupt pins/lines, and bridge controls for `BIFPLR4_1`.
- PCIe device/link/slot/root capability and control/status state, including link speed/width, ASPM/L1 PM, hot-plug and root error signaling.
- MSI and subsystem identity state.
- AER state: uncorrectable/correctable error status bits, masks, severity bits, ECRC controls, header logs, TLP prefix logs, root error reporting command/status, and error source IDs.
- DPC and root-port PIO diagnostic state for `BIFPLR3_1`.
- Link equalization state and per-lane preset/hint fields for both `BIFPLR3_1` and the visible portion of `BIFPLR4_1`.
- ESM capability bitmaps for many link data-rate increments in `BIFPLR3_1`.

The constants encode register layout only. The actual values live in device MMIO/configuration registers and are accessed elsewhere.

## Dependencies and Integration Points

This header depends on the wider generated AMD register-header convention:

- Offset/address definitions for the same register names are expected in sibling generated headers; this file only supplies field shifts and masks.
- AMDGPU field helpers such as `REG_GET_FIELD` and `REG_SET_FIELD` depend on the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming pattern.
- Consumers in AMDGPU, RAS, PCIe configuration, reset, error handling, and power-management code may include this header indirectly through ASIC-specific aggregate headers.
- The bit definitions mirror PCI/PCIe architectural concepts, including PCI bridge configuration space, PCI Express capability structures, Advanced Error Reporting, ACS, VC, DPC, L1 PM substates, and lane equalization.

No local include relationship is visible in this chunk because it is a middle segment of a large header.

## Risks and Edge Cases

- The chunk starts in the middle of `BIFPLR3_1_DEVICE_CNTL2`; a standalone review of this chunk cannot see the earlier shift definitions for fields such as completion timeout, ARI, AtomicOp, IDO, and LTR.
- The chunk ends in the middle of `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL`; the visible block has only the first two shift definitions and lacks the remaining shifts and masks.
- Many macros have names ending in `..._MASK_MASK` for mask-register fields, for example AER mask registers. This is intentional under the generator's `REGISTER__FIELD_MASK` convention, but it is easy to misread as duplication or a typo.
- Width varies by register: some masks are 8-bit or 16-bit PCI config fields, others are 32-bit enhanced-capability fields. Consumers must use the correct register width and access path.
- Several groups are repeated nearly verbatim between `BIFPLR3_1` and `BIFPLR4_1`. Copy/paste or generator drift between logical ports would be hard to spot manually; validation should compare against authoritative register specifications or generator input.
- Reserved masks are explicitly defined for several registers. Driver code should avoid writing reserved bits unless the hardware specification says the full reserved mask is safe for a particular operation.
- ESM capability bitmaps are dense generated enumerations. Off-by-one errors in shift/mask pairs would silently report incorrect supported data rates.

## Unresolved Cross-Chunk References

- Previous chunk: must provide the beginning of `BIFPLR3_1_DEVICE_CNTL2`, including the earlier `__SHIFT` definitions that pair with masks visible at lines 59039-59048.
- Previous chunk: likely contains earlier `BIFPLR3_1` PCIe capability/device/link/slot/root definitions before the `DEVICE_CNTL2` tail visible here.
- Next chunk: must complete `BIFPLR4_1_PCIE_LANE_10_EQUALIZATION_CNTL` by adding the missing upstream preset/hint shifts and all masks for lane 10.
- Next chunk: likely continues `BIFPLR4_1` lane equalization definitions for lanes beyond 10 and any following enhanced capabilities.
- Whole-file merge should confirm how `BIFPLR3_1` and `BIFPLR4_1` address blocks relate to neighboring `BIFPLR*_1` blocks and to the corresponding offset header.
