# Chunk Research: chunk_2fe7750d1f61_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 123266-125643

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It contains C preprocessor constants for PCIe/NBIO register bitfields, not executable code. The visible range starts in the middle of the `BIFPLR1_2_PCIE_DPC_STATUS` register definition, continues through the end of the `BIFPLR1_2` PCIe DPC/RP PIO/ESM/link-speed fields, enters the `nbio_pcie0_bifplr2_cfgdecp` address block, and then covers most of the `BIFPLR2_2` PCI/PCIe capability layout through part of `BIFPLR2_2_PCIE_ESM_CAP_5`.

The slice has 2,180 `#define` lines: 1,092 `__SHIFT` constants and 1,088 `_MASK` constants. The small imbalance is caused by chunk boundaries: the range begins after the `BIFPLR1_2_PCIE_DPC_STATUS` shifts and ends before all `BIFPLR2_2_PCIE_ESM_CAP_5` masks.

## APIs And Data Defined

The public API surface is generated preprocessor data. Consumers use macros shaped like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with register offsets from `nbio_7_7_0_offset.h` and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, and PCIe-port accessors.

Visible `BIFPLR1_2` groups cover the tail of one PCIe port/function register set:

- DPC status/error and RP PIO reporting: `PCIE_DPC_STATUS`, `PCIE_DPC_ERROR_SOURCE_ID`, `PCIE_RP_PIO_STATUS`, `MASK`, `SEVERITY`, `SYSERROR`, `EXCEPTION`, four TLP header logs, and four TLP prefix logs.
- ESM capability and control: `PCIE_ESM_CAP_LIST`, `ESM_HEADER_1`, `ESM_HEADER_2`, `ESM_STATUS`, `ESM_CTRL`, and `ESM_CAP_1` through `ESM_CAP_7`.
- 16 GT/s and 32 GT/s link capability/control/status registers.

Visible `BIFPLR2_2` groups start a new `nbio_pcie0_bifplr2_cfgdecp` address block and include:

- Conventional PCI config header fields: vendor/device IDs, command/status, revision/class fields, cache/latency/header/BIST, bus numbering, IO/memory/prefetchable bridge windows, interrupt fields, and bridge control.
- Power management and PCIe capabilities: PMI capability/status, PCIe capability header, device/link/slot/root capability, control, and status registers, plus device/link/slot generation-2 registers.
- MSI, SSID, MSI mapping, vendor-specific extended capabilities, virtual-channel capabilities/resources, device serial number, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substates, DPC/RP PIO, ESM, and the beginning of ESM capability bitmap 5.

Common bitfield patterns in this slice include single-bit flags such as `BUS_MASTER_EN`, `FATAL_ERR_DETECTED`, `LINK_TRAINING`, `DPC_INTERRUPT_ENABLE`, and `ESM_ENABLED`; packed numeric fields such as `MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, `LINK_SPEED`, `NEGOTIATED_LINK_WIDTH`, `NEXT_PTR`, `CAP_VER`, and `RP_PIO_FIRST_ERROR_POINTER`; full-width log payload fields such as `TLP_HDR`, `TLP_PREFIX`, and serial-number dwords; and large ESM speed-support bitmaps named by tenths of GT/s, for example `ESM_8P0G` through `ESM_40P0G` in the visible `BIFPLR1_2` range and `ESM_8P0G` through `ESM_20P9G` in the visible `BIFPLR2_2` range.

## Control Flow

There is no runtime control flow in this header chunk. The only "flow" is compile-time macro expansion:

1. NBIO code includes `nbio_7_7_0_offset.h` and `nbio_7_7_0_sh_mask.h`.
2. A consumer reads a register using a generated `reg...` offset macro from the offset header.
3. It extracts or updates fields using the corresponding `__SHIFT` and `_MASK` macros from this header, commonly through AMDGPU helper macros.
4. The resulting value is written back to hardware or used to interpret PCIe/NBIO status.

The chunk influences executable behavior indirectly. Incorrect masks or shifts would make otherwise valid C control paths test, clear, or program the wrong hardware bits, especially around PCIe link configuration, error reporting, DPC containment, ACS/multicast controls, L1 PM substates, and ESM equalization/speed-mode capabilities.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes by itself. Its constants describe hardware state layout.

Consumer-visible state includes PCI config-space command/status bits, bridge-window programming fields, PCIe power management state, device/link/slot/root capability and status, MSI addressing/data fields, AER correctable and uncorrectable error state, AER masks and severities, root error command/status, lane equalization controls for lanes 0-15, ACS control bits, multicast address/block/overlay BAR registers, L1 PM substate timing/control, DPC state, RP PIO error reporting/logging, and ESM capability/control/status bitmaps.

Several registers intentionally share the same offset in the matching offset header, so the masks in this chunk describe different portions or views of the same config dword. Examples visible through the paired offset data include `BIFPLR2_2_COMMAND` and `BIFPLR2_2_STATUS`, `BIFPLR2_2_DEVICE_ID` and `BIFPLR2_2_VENDOR_ID`, `BIFPLR2_2_PCIE_DPC_CAP_LIST` and `BIFPLR2_2_PCIE_DPC_CNTL`, and `BIFPLR2_2_PCIE_ESM_HEADER_2` and `BIFPLR2_2_PCIE_ESM_STATUS`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header and the matching offset header for NBIO 7.7.0 register access.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies the `regBIFPLR1_2_*` and `regBIFPLR2_2_*` register offsets and `_BASE_IDX` values. The visible matching offsets use base index `5`.
- AMDGPU register helpers outside this chunk perform the actual masking and shifting. The usual dependency is exact name matching between `reg<REGISTER>` offset macros and `<REGISTER>__<FIELD>` shift/mask macros.
- The field semantics correspond to PCI/PCIe capability structures and AMD NBIO-specific generated register maps. Similar generated data exists in neighboring NBIO variants such as `nbio_7_0_sh_mask.h`, but this file is the ASIC-specific contract for NBIO 7.7.0.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently corrupt PCIe capability programming or misreport hardware errors.
- Macro names are part of the API. Token-pasting helper macros and hand-written register code depend on exact register and field names.
- Shift/mask pairs must remain consistent: for single-bit fields the mask should equal `1 << shift`, while packed fields must cover the documented width at the documented shift.
- Chunk-local completeness checks are misleading at both boundaries. `BIFPLR1_2_PCIE_DPC_STATUS` has only its mask lines here because its shift lines are in the previous chunk, and `BIFPLR2_2_PCIE_ESM_CAP_5` has its remaining masks after line 125643.
- Duplicate offsets in the matching offset header are normal for config-space subfields and capability/control pairs. A duplicate offset is not automatically a bug.
- RP PIO status/mask/severity/syserror/exception groups repeat the same bit layout for config, IO, and memory unsupported-request/completer-abort/completion-timeout conditions. Copy/paste or generator drift in one group would compile but change error routing semantics.
- ESM capability bitmaps are dense and repetitive. Missing one speed bit or shifting the decimal-like field name sequence would be hard to catch by ordinary compilation.
- `BIFPLR1_2` and `BIFPLR2_2` blocks are structurally similar but address different PCIe config decode regions. Reusing one block's register prefix in the other would target the wrong hardware instance.

## Unresolved Cross-Chunk References

- Lines before 123266 contain the start of `BIFPLR1_2_PCIE_DPC_STATUS`, including its `__SHIFT` definitions, and the preceding `BIFPLR1_2` DPC capability/control fields.
- Lines after 125643 contain the rest of `BIFPLR2_2_PCIE_ESM_CAP_5`, then `BIFPLR2_2_PCIE_ESM_CAP_6`, `ESM_CAP_7`, later 16 GT/s and 32 GT/s link fields, and the file's later NBIO blocks and closing include guard.
- Absolute register addressing cannot be derived from this chunk alone; it requires `nbio_7_7_0_offset.h`, the SOC15 base tables, and the MMIO/PCIe-port access helpers.
- Runtime meaning depends on caller policy in NBIO/AMDGPU code: this chunk defines what bits mean, but not when PCIe error masks, DPC controls, ESM fields, ACS, multicast, L1 PM substate, or link-speed fields are read or written.
