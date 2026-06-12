# Chunk Research: chunk_cc243ae43b3a_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 39170-41612

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It exports preprocessor constants only; there are no functions, structs, runtime branches, or direct hardware accesses in this range. The public surface is the set of `#define` names that pair each register field with a `__SHIFT` value and a `_MASK` value. In this chunk there are 2,137 macro definitions across 2,443 source lines, with 1,067 shift macros and 1,070 mask macros.

The chunk begins in the middle of `BIF_CFG_DEV2_RC0_DEVICE_CAP` and ends in the middle of `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`, so both boundaries have unresolved neighboring definitions outside this chunk.

## Exported Register Macro Families

### `BIF_CFG_DEV2_RC0_*` PCIe Root-Complex Configuration

Lines 39170-40524 continue the `BIF_CFG_DEV2_RC0_*` PCIe configuration-space field definitions for device 2/root complex 0. The covered families include:

- PCIe device, link, slot, root, and second-generation capability/control/status registers: `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, `ROOT_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and subsystem capability registers: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data registers, `SSID_CAP_LIST`, `SSID_CAP`, `MSI_MAP_CAP_LIST`, and `MSI_MAP_CAP`.
- PCIe extended capability blocks: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, ACS, data link feature, 16 GT/s PHY, and lane margining capability registers.
- Per-lane repeated definitions for equalization and margining: `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`, `LANE_0_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT`, and `LANE_0_MARGINING_LANE_{CNTL,STATUS}` through `LANE_15_MARGINING_LANE_{CNTL,STATUS}`.

These macros expose masks for capability bits such as FLR, LTR, ACS, AER, DRS, OBFF, 10-bit tags, atomic operations, TLP prefixes, MSI extended data, and link bandwidth notifications. They also expose status and error bits for correctable/uncorrectable AER conditions, root error reporting, header/TLP-prefix logs, lane equalization state, and 16 GT/s parity mismatch status.

### `BIF_BX_PF1_*` and `BIF_BX1_*` Indirect/BIOS/System Registers

Lines 40525-40702 introduce address blocks `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` and `nbio_nbif0_bif_bx_SYSDEC`.

The `BIF_BX_PF1_*` group defines field masks for PF1 MMIO index/data access registers:

- `BIF_BX_PF1_MM_INDEX`
- `BIF_BX_PF1_MM_DATA`
- `BIF_BX_PF1_MM_INDEX_HI`

The `BIF_BX1_*` group defines PCIE index/data windows, SBIOS and BIOS scratch registers, BIF interrupt controls, and GFX MMIO register CAM address/remap/control/completion registers. The interrupt control fields expose RLC, VCE, and UVD interrupt enable, delay, and edge/level selection bits. Scratch and CAM registers are modeled as full-width or narrow address/remap fields.

### `RCC_STRAP1_*` Strap Registers

Lines 40703-41330 define the `nbio_nbif0_rcc_strap_BIFDEC1:1` address block. This is the densest state-configuration region in the chunk. It covers global BIF straps, device 0 downstream-port straps, and endpoint function straps for function 0 and function 1.

The global `RCC_STRAP1_RCC_BIF_STRAP*` fields expose boot/configuration strap state for link generation disabling, VGA/ROM/memory aperture settings, PX capability, error ignoring/reporting behavior, SWUS apertures, hardware/software revisions, DLF/16GT/margining enablement, slot power support, LTR/ASPM behavior, interlocks, power-break timers, and emergency power reduction.

The `RCC_STRAP1_RCC_DEV0_PORT_STRAP*` fields configure downstream-port identity and capabilities, including ARI/ACS/AER, device/subsystem/vendor/class IDs, interrupt pins, max payload and link width, lane reversal, hotplug, power limit, slot number, link speed, DPA/DSN/VC/PME capabilities, MSI, FLR, clock power management, completion timeout, and root-complex advertised capabilities.

The `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*` groups expose endpoint function straps for function enablement, device/vendor/class IDs, D1/D2 support, PASID/ATS/ACS/AER/DPA/DSN/VC capabilities, MSI/MSI-X behavior, PME/FLR/atomic support, aperture sizing, BAR and SR-IOV related behavior, VGA disable, VF mapping, GPUIOV VSEC revision, and register protection.

Some strap register comments have no visible field macros in this slice, such as `RCC_STRAP1_RCC_BIF_STRAP6`, `RCC_STRAP1_RCC_DEV0_EPF1_STRAP10`, `STRAP11`, `STRAP12`, and `STRAP7`; they may be reserved/empty definitions or may be completed in adjacent chunks.

### `RCC_EP_DEV0_1_*` Endpoint PCIe Registers

Lines 41331-41549 define the `nbio_nbif0_rcc_ep_dev0_BIFDEC1` address block for endpoint-side PCIe control.

The covered fields include:

- Scratch and core endpoint PCIe controls: unsupported-request reporting disable, malformed atomic operation behavior, LTR-message UR ignoring, hidden config decoding by generation, immediate PMI disable, and invalid PASID UR ignoring.
- Endpoint interrupt enable/status bits for correctable, non-fatal, fatal, unsupported request, miscellaneous, and power-state-change events.
- TX LTR control fields for snoop/non-snoop short/long values, requirements, LTR suppression outside D0, reset-on-link-down, flow-control checking for L1, and D-state write-data behavior.
- DPA support for function 1 and function 0: substate power allocation entries 0-7, function 0 DPA capability latency units/values, latency indicator, substate status, and compliance mode.
- TX/RX behavior controls: SNR/RO overrides, function-specific TPH disable, requester ID bus/device/function fields, AER error reporting/timer bits, poisoned advisory nonfatal strap, completion timeout disable, short/max prefix ignore, invalid PASID ignore, and RX TPH disable.
- Link speed straps for Gen2/Gen3/Gen4 enablement.

### `RCC_DWN_DEV0_1_*` Downstream PCIe Registers

Lines 41550-41600 define the `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` address block for downstream-side device 0 PCIe controls. The group includes reserved/scratch registers, write lock, unsupported-request reporting disable, LTR-message UR ignoring, extended-tag override, FLR extend mode, immediate PMI disable, completion-timeout relaxed-ordering disable, hidden config decode enables for Gen2/Gen3/Gen4, and downstream function 0 strap fields for function enable, multicast enable, MSI multi-message capability, clock power management, 64-bit master addressing, and master completion timeout.

### `RCC_DWNP_DEV0_1_*` Downstream-Port PCIe Registers

Lines 41601-41612 begin the `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` address block. This chunk fully covers `RCC_DWNP_DEV0_1_PCIE_ERR_CNTL` fields for error reporting disable, AER header log timeout, F0 timer expiry, and immediate error message sending. It only starts `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`; only `RX_IGNORE_MAX_PAYLOAD_ERR__SHIFT` is visible before the chunk ends.

## Control Flow and Data Flow

There is no executable control flow in this header range. The effective data flow is compile-time substitution:

1. A driver source includes this generated `*_sh_mask.h` file, usually with the matching NBIO offset/address header.
2. Call sites read or write an NBIO/PCIe register through MMIO, config-space, SMN, or indexed-access helpers defined elsewhere.
3. The `__SHIFT` constants position field values, and the `_MASK` constants isolate, clear, or test fields.
4. Runtime behavior depends on call-site ordering and hardware semantics, not on this header.

The repeated register families imply common call-site patterns such as read-modify-write for control bits, masked extraction for status/capability reporting, and per-lane loops for equalization or margining, but those loops are not present in this chunk.

## State Represented

The chunk describes several categories of hardware state:

- PCIe capability and control state: payload size, read request size, link speed/width, ASPM/power management, DRS, slot/hotplug, MSI, VC, ACS, DLF, 16 GT/s PHY, and margining/equalization.
- Error-reporting state: AER correctable/uncorrectable status, mask, severity, root error command/status, error source IDs, header logs, TLP prefix logs, endpoint/downstream error-control timers, and interrupt enables/statuses.
- Boot/strap state: strap-derived advertised capabilities, IDs, aperture sizes, link-generation enables/disables, SR-IOV/VF behavior, function enablement, BAR behavior, and power/interlock configuration.
- Scratch/indexed access state: BIOS/SBIOS scratch registers, PCIe index/data apertures, PF1 MMIO index/data windows, and GFX MMIO CAM mapping registers.
- Endpoint/downstream operational state: LTR/DPA/PME behavior, TX/RX error ignore controls, requester ID fields, hidden register decode enables, and FLR timeout extension.

## Dependencies and Integration Points

This file depends on the C preprocessor and on naming consistency with generated AMDGPU register offset headers for NBIO 7.2.0. The macros here are useful only when paired with register address definitions and low-level read/write helpers in other AMDGPU/NBIO code.

Integration points visible from naming:

- `BIF_CFG_DEV2_RC0_*` definitions align with PCI/PCIe configuration-space capability layouts.
- `BIF_BX1_PCIE_INDEX/DATA` and related index registers imply indirect register access through paired index/data windows.
- `RCC_STRAP1_*` definitions mirror boot-time strap state consumed by BIOS/firmware and driver capability detection.
- `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, and `RCC_DWNP_DEV0_1_*` distinguish endpoint, downstream, and downstream-port register blocks for device 0.

The header itself does not include type definitions, helper functions, locking, or register access ordering. Those dependencies are outside this chunk.

## Risks and Correctness Concerns

- Boundary truncation: the chunk starts after the first `BIF_CFG_DEV2_RC0_DEVICE_CAP` shift definitions and ends after only one `RCC_DWNP_DEV0_1_PCIE_RX_CNTL` shift macro. A merged file report must reconcile adjacent chunks before claiming complete register coverage.
- Generated-name fragility: call sites usually depend on exact macro spelling. Any regeneration mismatch, renamed field, or duplicate macro from a different ASIC version can silently change register programming behavior at compile time.
- Width ambiguity: masks use `L` suffixes and are intended as 32-bit field masks, but C type width depends on target ABI. Call sites should use unsigned 32-bit register types when combining these constants.
- Repeated per-lane/per-function definitions are easy to misuse by copy-paste. Lane 0-15 equalization/margining and F0/F1 strap/DPA fields have similar names but are not interchangeable.
- Hardware side effects are not visible here. Bits named as status, error, timer expired, write lock, FLR, reset, or interrupt enable may be write-one-to-clear, sticky, strap-latched, or protected in actual hardware. The masks alone do not encode access semantics.
- Several fields intentionally mask error reporting or ignore malformed/unsupported PCIe traffic. Incorrect use can hide AER, PASID, prefix, payload, completion-timeout, or LTR errors.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `BIF_CFG_DEV2_RC0_DEVICE_CAP`, including its comment and earlier shift definitions. This chunk begins at `BIF_CFG_DEV2_RC0_DEVICE_CAP__L1_ACCEPTABLE_LATENCY__SHIFT`.
- The `BIF_CFG_DEV2_RC0_*` capability list likely starts before this chunk with PM capability and PCIe capability-list fields; line 39170 follows those earlier definitions.
- Empty or comment-only strap entries in this slice may be reserved registers, but adjacent chunks or the paired offset header are needed to confirm address allocation.
- The following chunk must complete `RCC_DWNP_DEV0_1_PCIE_RX_CNTL` masks and any subsequent `RCC_DWNP_DEV0_1_*` registers.
- Register addresses, access methods, reset values, and hardware access semantics are not present in `*_sh_mask.h`; they must be researched in the paired offset/header files and consuming driver code.
