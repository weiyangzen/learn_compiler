# Chunk Research: chunk_ffd17a5239ad_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 73399-75822

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header segment. It contains only C preprocessor `#define` constants and register-name comments; it defines no functions, types, storage, inline helpers, or executable logic.

The requested range contains 2,167 visible `#define` lines and 255 visible register/comment lines. It starts mid-register with the final visible mask for `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT`, continues through the rest of the `BIFPLR0_0` PCIe link-register field definitions in this area, switches at line 73979 to the `nbio_pcie0_bifplr1_cfgdecp` address block, and ends mid-register inside `BIFPLR1_0_PCIE_ESM_CAP_7`.

Major visible areas are:

- `BIFPLR0_0` per-lane 16 GT equalization presets for lanes 8-15, plus the tail of lane 7.
- `BIFPLR0_0` PCIe margining enhanced capability, port/lane margining control and status for lanes 0-15.
- `BIFPLR0_0` CCIX and ESM capability/control/status fields, including per-lane 20 GT and 25 GT ESM equalization presets.
- The start and most of the `BIFPLR1_0` PCI/PCIe configuration-space bitfield map: base PCI bridge config, PM, MSI, PCIe capability, VC, AER, secondary PCIe, ACS, multicast, L1 PM substates, DPC/RP PIO, and ESM capability fields.

## APIs And Macro Surface

The public surface is macro-only. Each field is exposed through the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` for the starting bit position.
- `<REGISTER>__<FIELD>_MASK` for the bit mask, usually with an `L` suffix.

Consumers pair these constants with matching register offsets from `nbio_7_2_0_offset.h` and AMDGPU register helpers or token-pasting macros. Direct includes of this header are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`; display resource files include the matching offset header.

Important macro families in this chunk include:

- `BIFPLR0_0_LANE_[8-15]_EQUALIZATION_CNTL_16GT`: downstream/upstream 16 GT TX preset fields at nibbles `0x0` and `0x4` with masks `0x0F` and `0xF0`.
- `BIFPLR0_0_LANE_[0-15]_MARGINING_LANE_CNTL` and `_STATUS`: lane receiver number, margin type, usage model, and margin payload fields, mirrored between control and status registers.
- `BIFPLR0_0_PCIE_CCIX_*`: CCIX capability list/header, ESM capability/status/control, supported data-rate bits, optimized TLP format support, and ESM lane equalization controls for 20 GT and 25 GT.
- `BIFPLR1_0_*`: standard PCI bridge configuration registers such as vendor/device IDs, command/status, class/revision, bus numbering, I/O and memory windows, interrupt and bridge control, ROM base, capability pointers, and subsystem IDs.
- `BIFPLR1_0_PCIE_*`: PCIe capability registers for device/link/slot/root controls and statuses, Gen2+ device/link fields, MSI, vendor-specific and virtual-channel capabilities, AER status/mask/severity/logging, secondary PCIe link equalization, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM.
- `BIFPLR1_0_PCIE_LANE_[0-15]_EQUALIZATION_CNTL`: per-lane downstream/upstream TX preset and RX preset-hint fields.
- `BIFPLR1_0_PCIE_ESM_CAP_[1-7]`: bitmaps advertising supported ESM speeds in 0.1 GT/s-style increments, covering 8.0G through the partial 27.5G range visible in this chunk.

## Control Flow

There is no direct runtime control flow in this chunk. The constants describe bit placement for external MMIO or configuration-space access code.

The implied consuming flows are:

- Link training/equalization code can program or inspect per-lane presets through the 16 GT, 20 GT, 25 GT, and PCIe lane equalization fields.
- PCIe margining software can check capability-list and port-ready bits, write lane margining control fields, then read back corresponding lane status fields.
- CCIX/ESM control code can select ESM data rates, enable ESM, request calibration, set reach/retimer/timeout fields, and poll ESM status or calibration-complete bits.
- PCI/PCIe configuration code can update bridge command, bus/window, power management, MSI, link, slot, root, VC, ACS, multicast, DPC, and L1 PM substate controls while reading status and capability fields.
- AER and RP PIO error-handling code can read status bits, set masks/severity/sys-error/exception policies, inspect header/prefix logs, and identify first-error/source fields.

The header does not encode access permissions, reset values, write-one-to-clear behavior, or required programming sequences; those semantics must come from the hardware specification or consumers.

## State Represented

This chunk has no mutable software state. It models hardware/configuration state through packed field constants:

- Link and lane state: current/target link speed, negotiated width, link training, data-link active, bandwidth notifications, DRS, equalization completion phases, per-lane error bits, and lane TX/RX preset hints.
- PCI bridge state: command enables, status errors, bus numbering, I/O and memory aperture bounds, bridge reset/control bits, interrupt line/pin, capability pointers, and subsystem identity.
- Power-management state: PM capability/status control, PME enable/status, L1.1/L1.2 support/enables, common-mode restore and power-on timing values.
- Interrupt and message state: MSI enable/count/address/data, root error command/status, advanced error interrupt message number, DPC interrupt/status bits, and RP PIO policy bits.
- Error state: correctable/uncorrectable AER status, mask, severity, ECRC controls, TLP header logs, TLP prefix logs, root error source IDs, DPC trigger reason/source, and RP PIO CFG/IO/MEM UR/CA/CTO classes.
- Isolation and routing state: ACS capability/control, virtual channel arbitration/resource maps, multicast group/window/block/overlay fields, and CCIX optimized TLP format enable.
- ESM capability/control state: CCIX ESM support bits for common PCIe rates, BIFPLR1 ESM enable/status fields, and dense ESM speed-capability bitmaps.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies the matching register addresses/offsets. This chunk supplies only field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both the offset and shift/mask headers and is a direct consumer for NBIO 7.2 register access.
- AMDGPU register helpers and generated token-pasting macros outside this chunk are required to combine register names, masks, shifts, and values.
- Correctness depends on the generated ASIC register database behind both the offset and shift/mask headers. The source chunk itself provides no validation of field access width, read/write attributes, or reset values.
- Adjacent chunks are required for complete definitions at both boundaries of this requested range.

## Risks

- The range starts with only `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT__LANE_7_USP_16GT_TX_PRESET_MASK`; the register comment and earlier lane-7 shift/mask definitions are outside the chunk.
- The range ends after `BIFPLR1_0_PCIE_ESM_CAP_7__ESM_27P5G__SHIFT`; the remaining shifts and all masks for `PCIE_ESM_CAP_7` are outside the chunk.
- Many register families are mechanically repeated across lanes, virtual channels, capability-list headers, and AER/RP PIO status-mask-severity groups. A generator or copy/paste mismatch would compile but could target the wrong bit.
- Names such as `_STATUS`, `_MASK`, `_SEVERITY`, `_CLR`, `_ENABLE`, `_PENDING`, `_TRIGGER`, and `_LOG` imply different hardware semantics, but this header cannot distinguish read-only, write-one-to-clear, self-clearing, sticky, or normal read/write fields.
- Full-width masks such as `0xFFFFFFFFL` appear beside 8-bit, 16-bit, and 32-bit fields. Consumers must use the correct register access width and preserve reserved bits during read-modify-write.
- Error-policy fields are especially sensitive: changing AER masks/severity, root error reporting, DPC controls, ACS controls, or RP PIO sys-error/exception settings can alter platform error handling and isolation behavior.
- CCIX/ESM and per-lane equalization controls influence link training. Programming unsupported rate bits, wrong TX presets, or timeout/reach/retimer fields could break link bring-up or recovery.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT` and to capture the earlier lane 0-7 16 GT equalization definitions.
- Previous chunk: required to identify any immediately preceding BIFPLR0 capability/register groups that feed into the margining and CCIX blocks visible here.
- Next chunk: required to complete `BIFPLR1_0_PCIE_ESM_CAP_7`, including `ESM_27P6G` through `ESM_28P0G` shifts and all visible masks.
- Next chunk: begins the following BIFPLR1 data-link feature and 16 GT PHY capability groups, so ESM capability-list chaining and later enhanced-capability order are not complete in this chunk.
- External driver code and hardware documentation are required to resolve field reset values, access permissions, side effects, and required ordering for margining, CCIX/ESM, AER, DPC, ACS, VC, multicast, and L1 PM substate programming.
