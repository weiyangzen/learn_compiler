# Chunk Research: chunk_c4fa45fd2280_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 63847-66233

## Scope

This chunk is a generated AMD NBIO 7.0 register bitfield mask/shift header segment. It contains preprocessor constants only: visible register fields are exposed as `__SHIFT` and `__MASK` macros, with comment headers naming the hardware register blocks. There are no C functions, structs, enums, runtime branches, or direct MMIO operations in this range.

The requested range starts in the middle of the `BIFPLR5_1_PCIE_ESM_CAP_4` definition, completes the BIFPLR5_1 ESM capability bitmap tail, defines the full visible `nbio_pcie0_bifplr6_cfgdecp` address block, and then enters the `nbio_pcie0_bifp0_pciedir_p` direct PCIe-port block through the first part of physical-layer error injection.

## APIs Defined In This Chunk

The API surface is the generated macro namespace consumed by AMDGPU register programming and decoding code:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Callers combine these constants with paired register offset headers and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, `WREG32`, and SOC15-style register accessors outside this file.

### BIFPLR5_1 ESM Capability Tail

Lines 63847-64087 finish the previous BIFPLR5_1 PCIe Equalization Search Mode capability bitmap series:

- The chunk begins inside `BIFPLR5_1_PCIE_ESM_CAP_4`; the `ESM_16P0G` through part of `ESM_18P7G` shifts are visible at the top, with matching masks for `ESM_16P0G` through `ESM_18P9G`.
- `BIFPLR5_1_PCIE_ESM_CAP_5` maps `ESM_19P0G` through `ESM_21P9G` to one-bit shift and mask entries.
- `BIFPLR5_1_PCIE_ESM_CAP_6` maps `ESM_22P0G` through `ESM_24P9G`.
- `BIFPLR5_1_PCIE_ESM_CAP_7` continues the ESM bitmap beyond that range and ends immediately before the next address block.

These macros represent supported PCIe ESM data-rate/setting capability bits for the previous BIFPLR5_1 block. Their register header and the beginning of `CAP_4` are outside the chunk.

### BIFPLR6_1 PCI Configuration Header And Bridge Registers

Lines 64090-64271 begin `addressBlock: nbio_pcie0_bifplr6_cfgdecp` and define standard PCI/PCIe configuration-space and bridge fields for `BIFPLR6_1`:

- Device identity and class fields: `VENDOR_ID`, `DEVICE_ID`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, and `BIST`.
- PCI command/status control: `COMMAND` and `STATUS` expose I/O, memory, bus-master, special-cycle, invalidate, VGA, parity, SERR, fast-back-to-back, interrupt-disable, capability-list, interrupt, devsel, master abort, target abort, parity, and related bits.
- Bridge window and bus topology fields: `SUB_BUS_NUMBER_LATENCY`, `IO_BASE_LIMIT`, `SECONDARY_STATUS`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, `PREF_BASE_UPPER`, `PREF_LIMIT_UPPER`, and `IO_BASE_LIMIT_HI`.
- Capability pointer and interrupt/bridge controls: `CAP_PTR`, `INTERRUPT_LINE`, `INTERRUPT_PIN`, `IRQ_BRIDGE_CNTL`, and `EXT_BRIDGE_CNTL`.

### Power Management, PCIe Core, Device, Link, Slot, And Root Capability Registers

Lines 64272-64631 define conventional PCI PM and PCIe capability registers:

- PM capability/list/status: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL` cover capability IDs, version, D1/D2 support, PME clock/support, aux current, power state, PME enable/status, data select/scale, B2/B3 support, and soft reset.
- PCIe capability base: `PCIE_CAP_LIST` and `PCIE_CAP` expose capability ID, next pointer, version, device/port type, slot implementation, and interrupt message number.
- Device capability/control/status: `DEVICE_CAP`, `DEVICE_CNTL`, and `DEVICE_STATUS` define payload size, phantom functions, extended tags, L0s/L1 latency, role-based error reporting, captured slot power, error reporting enables, relaxed ordering, max payload/read request, FLR, AUX power, transaction pending, and error status bits.
- Link capability/control/status: `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS` define link speed/width, ASPM, L0s/L1 exit latency, clock/power management, link bandwidth notification, common clock, retrain, disable, active-state flags, negotiated speed/width, slot clock config, and bandwidth-management/status bits.
- Slot/root capability and control/status: `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, and `ROOT_STATUS` define hotplug, MRL, presence, power controller, attention/power indicators, PME, CRS visibility, and root PME request/status fields.
- PCIe capability version 2 blocks: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2` define completion timeout, ARI, atomic ops, IDO, LTR, OBFF, TLP prefixes, supported/target link speed, equalization, SKP OS support, and reserved fields.

### MSI, SSID, MSI Mapping, Vendor-Specific, And Virtual Channel Capabilities

Lines 64634-64788 define additional BIFPLR6_1 capability structures:

- MSI registers: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, `MSI_MSG_DATA`, and `MSI_MSG_DATA_64`.
- Subsystem ID registers: `SSID_CAP_LIST` and `SSID_CAP`.
- MSI mapping registers: `MSI_MAP_CAP_LIST`, `MSI_MAP_CAP`, `MSI_MAP_ADDR_LO`, and `MSI_MAP_ADDR_HI`.
- Vendor-specific enhanced capability: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Virtual channel registers: `PCIE_VC_ENH_CAP_LIST`, `PCIE_PORT_VC_CAP_REG1`, `PCIE_PORT_VC_CAP_REG2`, `PCIE_PORT_VC_CNTL`, `PCIE_PORT_VC_STATUS`, `PCIE_VC0_RESOURCE_CAP`, `PCIE_VC0_RESOURCE_CNTL`, `PCIE_VC0_RESOURCE_STATUS`, `PCIE_VC1_RESOURCE_CAP`, `PCIE_VC1_RESOURCE_CNTL`, and `PCIE_VC1_RESOURCE_STATUS`.

These macros model capability-list linkage, MSI configuration, subsystem identifiers, vendor scratch fields, and VC0/VC1 traffic-class mapping, arbitration, enablement, and negotiation state.

### Serial Number, Advanced Error Reporting, Secondary Link, ACS, MC, L1 PM, And DPC

Lines 64793-65491 define most of the BIFPLR6_1 extended PCIe capability set:

- Device serial number: `PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`, `PCIE_DEV_SERIAL_NUM_DW1`, and `PCIE_DEV_SERIAL_NUM_DW2`.
- Advanced Error Reporting: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, `PCIE_ROOT_ERR_CMD`, `PCIE_ROOT_ERR_STATUS`, `PCIE_ERR_SRC_ID`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`.
- Secondary PCIe link and equalization: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and per-lane equalization controls for lanes 0 through 15.
- Access Control Services: `PCIE_ACS_ENH_CAP_LIST`, `PCIE_ACS_CAP`, and `PCIE_ACS_CNTL`.
- Multicast capability: `PCIE_MC_ENH_CAP_LIST`, `PCIE_MC_CAP`, `PCIE_MC_CNTL`, multicast address/receive/block registers, untranslated block registers, and overlay BAR registers.
- L1 PM substates: `PCIE_L1_PM_SUB_CAP_LIST`, `PCIE_L1_PM_SUB_CAP`, `PCIE_L1_PM_SUB_CNTL`, and `PCIE_L1_PM_SUB_CNTL2`.
- Downstream Port Containment and RP PIO logging: `PCIE_DPC_ENH_CAP_LIST`, `PCIE_DPC_CAP_LIST`, `PCIE_DPC_CNTL`, `PCIE_DPC_STATUS`, `PCIE_DPC_ERROR_SOURCE_ID`, `PCIE_RP_PIO_STATUS`, `PCIE_RP_PIO_MASK`, `PCIE_RP_PIO_SEVERITY`, `PCIE_RP_PIO_SYSERROR`, `PCIE_RP_PIO_EXCEPTION`, `PCIE_RP_PIO_HDR_LOG0` through `HDR_LOG3`, `PCIE_RP_PIO_IMPSPEC_LOG`, and `PCIE_RP_PIO_PREFIX_LOG0` through `PREFIX_LOG3`.

These fields are used for PCIe reliability, error classification/masking, root-port error reporting, lane equalization diagnostics, access control, multicast windows, low-power substates, containment, and PIO first-error/header logging.

### BIFPLR6_1 ESM Capability Block

Lines 65494-65931 define the BIFPLR6_1 PCIe ESM capability:

- `PCIE_ESM_CAP_LIST`, `PCIE_ESM_HEADER_1`, and `PCIE_ESM_HEADER_2` expose the enhanced capability list metadata, ESM vendor ID, revision, length, and capability ID.
- `PCIE_ESM_STATUS` exposes minimum time-in-electrical-idle value and scale.
- `PCIE_ESM_CTRL` exposes Gen3 and Gen4 data-rate selections plus the ESM enable bit.
- `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7` provide one-bit capability maps for supported ESM data-rate/settings. The visible names progress by tenths, starting at `ESM_8P0G` in `CAP_1` and continuing through higher ranges in later capability registers.

The BIFPLR6_1 ESM block mirrors the BIFPLR5_1 ESM capability pattern visible at the chunk start, but belongs to the new BIFPLR6_1 address block.

### BIFP0 PCIe Direct-Port Registers

Lines 65934-66233 start `addressBlock: nbio_pcie0_bifp0_pciedir_p` and define the beginning of the direct PCIe-port register mask set:

- Basic port registers: `BIFP0_PCIEP_RESERVED`, `BIFP0_PCIEP_SCRATCH`, and `BIFP0_PCIEP_PORT_CNTL`.
- Transmit-side controls and identifiers: `BIFP0_PCIE_TX_CNTL`, `BIFP0_PCIE_TX_REQUESTER_ID`, `BIFP0_PCIE_TX_VENDOR_SPECIFIC`, `BIFP0_PCIE_TX_REQUEST_NUM_CNTL`, `BIFP0_PCIE_TX_SEQ`, `BIFP0_PCIE_TX_REPLAY`, and `BIFP0_PCIE_TX_ACK_LATENCY_LIMIT`.
- Flow-control credit registers: `BIFP0_PCIE_TX_CREDITS_ADVT_P`, `ADVT_NP`, `ADVT_CPL`, `INIT_P`, `INIT_NP`, `INIT_CPL`, `TX_CREDITS_STATUS`, `TX_CREDITS_FCU_THRESHOLD`, `BIFP0_PCIE_FC_P`, `FC_NP`, and `FC_CPL`.
- Link lane status: `BIFP0_PCIE_P_PORT_LANE_STATUS`.
- Error and receive controls: `BIFP0_PCIE_ERR_CNTL`, `BIFP0_PCIE_RX_CNTL`, `BIFP0_PCIE_RX_EXPECTED_SEQNUM`, `BIFP0_PCIE_RX_VENDOR_SPECIFIC`, and `BIFP0_PCIE_RX_CNTL3`.
- Receive credit allocation: `BIFP0_PCIE_RX_CREDITS_ALLOCATED_P`, `RX_CREDITS_ALLOCATED_NP`, and `RX_CREDITS_ALLOCATED_CPL`.
- Physical-layer error injection begins at `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`, with fields for lane, framing, SKP parity/LFSR, loopback underflow/overflow, deskew, 8b/10b disparity/decode, SKP OS, invalid ordered-set identifier, and bad sync header injection. The next transaction-layer error-injection register starts after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only practical flow is compile-time inclusion: once this header is included, the macros become available to C translation units that program or decode NBIO PCIe registers.

Runtime control flow that depends on these macros is outside this file:

- PCIe enumeration, bridge configuration, hotplug, PME, MSI, LTR, OBFF, ASPM, and link-training paths can pack or decode the BIFPLR6_1 PCI/PCIe capability fields.
- AER, DPC, RP PIO, ACS, multicast, L1 PM substate, and equalization handlers can decode status bits, program masks/severity/control bits, and read logging registers.
- Low-level PCIe port bring-up, credit accounting, replay/ACK handling, receive filtering, and error injection paths can use the BIFP0 direct-port masks.

## State And Data Effects

This chunk has no direct state mutation. It defines numeric constants for fields in memory-mapped or config-space hardware registers.

The represented hardware state includes:

- BIFPLR5_1 and BIFPLR6_1 ESM capability bitmaps and ESM enable/rate/status controls.
- BIFPLR6_1 PCI identity, class code, command/status, bus numbering, memory/I/O window, interrupt, bridge-control, and capability-list state.
- PCIe device/link/slot/root configuration and status, including error enables, payload sizes, ASPM/LTR/OBFF, link speed/width, equalization, hotplug, PME, CRS visibility, and slot power controls.
- MSI message control/address/data, subsystem IDs, MSI mapping, vendor-specific scratch registers, and virtual-channel arbitration/resource state.
- AER/DPC/RP PIO state, including uncorrectable/correctable status, masks, severity, root error command/status, source IDs, header/TLP prefix logs, PIO masks/severity/syserror/exception, and containment trigger state.
- ACS, multicast, L1 PM substate, secondary link/equalization, lane error, and per-lane equalization control state.
- BIFP0 direct PCIe port transmit/receive state, including requester IDs, sequence/replay/ACK latency, advertised/initial/current credits, lane reversal/width, receive filtering, timeouts, PASID-related unsupported-request filtering, and RX credit allocation.
- BIFP0 physical-layer error-injection controls for targeted testing or hardware validation paths.

## Dependencies

- Register offsets are not defined in this `*_sh_mask.h` chunk. Consumers need paired NBIO 7.0 offset headers, generated register declarations, or SOC15/IP discovery tables to locate each register.
- Correct use depends on AMDGPU register helper APIs that apply masks and shifts consistently, especially `REG_SET_FIELD`/`REG_GET_FIELD` style helpers.
- The visible names mirror PCI/PCIe specification concepts, but access type, reset value, write-one-to-clear behavior, sequencing rules, and legal values are outside this chunk.
- The macros are ASIC/IP-version ABI constants. Similar BIFPLR, BIFP, or PCIe fields in other NBIO versions may not have identical positions or masks.
- Error-injection fields likely require external validation/debug gating and hardware sequencing not expressible in this header.

## Risks And Invariants

- The chunk boundaries split definitions. The first visible line is inside `BIFPLR5_1_PCIE_ESM_CAP_4`, and the final visible line is inside `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`; both neighboring chunks are needed for complete register definitions.
- These constants are hardware ABI. Any incorrect mask or shift can break PCIe config-space programming, error reporting, link training, interrupt routing, virtualization isolation, or direct-port diagnostics.
- Many fields are status or error bits with likely write-one-to-clear or sticky semantics. This header only provides bit positions; callers must preserve the correct access model from hardware documentation.
- Capability-list `NEXT_PTR`, enhanced-capability `CAP_ID/CAP_VER/NEXT_PTR`, and header length fields are structural. Incorrect decoding can desynchronize PCIe capability walking.
- Error reporting and containment fields are reliability-sensitive. Misprogramming AER/DPC/RP PIO masks or severities can hide fatal PCIe errors or trigger unnecessary containment/recovery.
- ACS, requester-ID, PASID-related RX ignore bits, MSI mapping, and VF/PF-facing PCIe controls are security-sensitive in virtualized or multi-function GPU configurations.
- Link, equalization, ESM, ASPM, L1 PM substate, credit, replay, ACK latency, and RX timeout fields are timing-sensitive. Wrong values can cause intermittent link instability or data-path hangs.
- Error-injection fields must not be used in normal production paths without strict gating because they intentionally synthesize physical-layer failures.
- Numeric masks use an `L` suffix. Normal kernel register helpers should keep operations at the expected register width and avoid signedness or promotion surprises.
- Reserved masks are exposed for some registers. Driver code should preserve reserved bits according to the hardware programming model rather than using them as writable fields.

## Unresolved Cross-Chunk References

- The start of `BIFPLR5_1_PCIE_ESM_CAP_4`, including its comment header and some shift entries, is before line 63847.
- Earlier BIFPLR5_1 PCIe/ESM capability registers and any address-block context for BIFPLR5_1 are outside this requested range.
- The remainder of `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL` and the following `BIFP0_PCIEP_ERROR_INJECT_TRANSACTION` definitions continue after line 66233.
- Later BIFP0 direct-port registers beyond the first physical-layer error-injection block are outside this chunk.
- Register offset definitions, reset values, access permissions, generated-source metadata, and hardware programming sequences are not present in this mask header segment.
- Actual AMDGPU call sites that include this file and decide when to read, write, preserve, poll, or clear these fields are in other source files and must be researched separately.
