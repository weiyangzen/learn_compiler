# Chunk Research: chunk_5b0072d3c822_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 109395-111825

## Scope

This chunk is a data-only slice of the generated NBIO 7.2.0 shift/mask header. It defines C preprocessor constants for PCIe/NBIO register bit fields, mainly for `BIFPLR0_1` PCIe root-port capability space, then crosses into the next address block `nbio_pcie0_bifplr1_cfgdecp` and begins `BIFPLR1_1` bridge/configuration fields.

The range contains no functions, structs, enums, inline helpers, or executable statements. It contributes 2,161 visible `#define` lines across 267 register-comment blocks. Each visible field normally has a paired `__SHIFT` macro and `__MASK` macro, with numeric constants using hexadecimal literals and `L` suffixes for masks.

The requested slice starts exactly at `//BIFPLR0_1_SLOT_CNTL`. The preceding `BIFPLR0_1_SLOT_CAP` masks are outside this chunk. The requested slice ends inside `BIFPLR1_1_DEVICE_CNTL` after the `RELAXED_ORD_EN__SHIFT` define; the remaining `DEVICE_CNTL` shifts and all masks are outside this chunk.

## APIs And Data Defined

The public API surface is a generated macro namespace with names of the form:

- `BIFPLR0_1_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR0_1_<REGISTER>__<FIELD>_MASK`
- `BIFPLR1_1_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR1_1_<REGISTER>__<FIELD>_MASK`

These macros are meant to be consumed with the matching register-offset header and AMD register access helpers that compose field values with masks and shifts.

Major visible `BIFPLR0_1` groups include:

- PCIe slot/root/device/link capability fields: `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, `ROOT_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot capability/control/status 2 registers.
- MSI and subsystem identity capabilities: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data registers, `SSID_CAP_LIST`, `SSID_CAP`, `MSI_MAP_CAP_LIST`, and `MSI_MAP_CAP`.
- Vendor-specific and virtual-channel capabilities: `PCIE_VENDOR_SPECIFIC_*`, `PCIE_VC_ENH_CAP_LIST`, `PCIE_PORT_VC_*`, `PCIE_VC0_RESOURCE_*`, and `PCIE_VC1_RESOURCE_*`.
- PCIe device serial number and Advanced Error Reporting: `PCIE_DEV_SERIAL_NUM_*`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, source IDs, and TLP prefix logs.
- Secondary PCIe extended capability and equalization fields: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and lane 0-15 equalization controls.
- ACS and multicast capability groups: `PCIE_ACS_*` and `PCIE_MC_*`.
- L1 PM substates: `PCIE_L1_PM_SUB_CAP_LIST`, `PCIE_L1_PM_SUB_CAP`, `PCIE_L1_PM_SUB_CNTL`, and `PCIE_L1_PM_SUB_CNTL2`.
- Downstream Port Containment and RP PIO logging: `PCIE_DPC_*`, `PCIE_RP_PIO_STATUS`, `MASK`, `SEVERITY`, `SYSERROR`, `EXCEPTION`, header logs, and prefix logs.
- ESM and data-link feature capabilities: `PCIE_ESM_*`, `DATA_LINK_FEATURE_*`, `PCIE_PHY_16GT_ENH_CAP_LIST`, 16 GT/s link status/parity/equalization fields, margining capability/status, lane 0-15 margining control/status, CCIX ESM capability/control/status, and 20 GT/s plus 25 GT/s ESM lane equalization presets.
- End-of-`BIFPLR0_1` transfer controls: `PCIE_CCIX_TRANS_CAP` and `PCIE_CCIX_TRANS_CNTL`.

The visible `BIFPLR1_1` section starts a new address block at line 111541 and covers standard PCI/PCIe bridge configuration fields through the beginning of device control:

- Basic identity and command/status registers: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, cache/latency/header/BIST fields.
- Bridge bus and window configuration: `SUB_BUS_NUMBER_LATENCY`, `IO_BASE_LIMIT`, `SECONDARY_STATUS`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, upper prefetchable base/limit, and high IO base/limit.
- Capability pointer, ROM base, interrupt line/pin, bridge control, extended bridge control, vendor capability, adapter ID, power-management capability/status-control, PCIe capability list/header, `DEVICE_CAP`, and the first few `DEVICE_CNTL` shift definitions.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time metadata for bitfield packing and extraction.

The typical consuming flow is:

1. A driver source includes this header and the matching NBIO offset/base headers for the same ASIC/IP version.
2. Code selects a symbolic register and field name, usually through token-pasting register macros or generated register tables.
3. A field value is shifted by `__SHIFT`, masked by `__MASK`, then written through an MMIO/config-space update helper; or a read value is masked and shifted back to a logical field value.
4. Hardware behavior changes in the PCIe/NBIO block, not in this header.

Because this file contains only constants, all control-flow impact is indirect. Incorrect constants can make otherwise valid driver logic test, clear, report, or program the wrong PCIe capability bit.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state fields that consumers may read or update.

Important hardware state represented here includes:

- Hotplug, slot status, root PME, PME interrupt, and root error reporting enable/status bits.
- PCIe capability 2 controls such as completion timeout, ARI, AtomicOp routing/completion, IDO, LTR, OBFF, TLP prefix handling, emergency power reduction, and FRS support.
- Link speed/equalization state for 8 GT/s, 16 GT/s, 20 GT/s, and 25 GT/s paths, including per-lane presets and parity mismatch status.
- MSI message address/data fields and MSI mapping enable/fixed/type fields.
- Advanced Error Reporting status, masks, severity, header logs, root error command/status, and error source IDs.
- ACS, multicast, virtual-channel, L1 PM substate, DPC, RP PIO, ESM, DLF, margining, CCIX, and transfer capability/control state.
- Bridge configuration and decode state in the `BIFPLR1_1` portion: command/status bits, memory/IO windows, bus numbering, interrupt routing, power-management state, and PCIe device capability/control fields.

## Dependencies

- This header depends on consumers using the matching NBIO 7.2.0 register-offset definitions; masks/shifts alone do not identify register addresses.
- It is part of the AMDGPU ASIC register-header set under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/`.
- Callers likely use AMD register helper macros that expect the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern. Any token-pasting consumer depends on exact spelling.
- PCIe/NBIO implementation code outside this chunk supplies the semantic operations: enabling/disabling PCIe features, programming link state, handling AER/DPC/error interrupts, configuring bridge windows, or exposing capability data.
- Hardware-defined PCI/PCIe capability layouts are an external dependency. This header encodes those layouts for the NBIO 7.2.0 ASIC variant but does not explain the policy for when fields should be changed.

## Risks And Invariants

- The main invariant is register-map fidelity. A wrong mask, shift, prefix, or field name can compile cleanly while targeting the wrong bit in hardware.
- `__SHIFT` and `_MASK` pairs must remain aligned. Most fields in this chunk have both, but the chunk boundary cuts `BIFPLR1_1_DEVICE_CNTL` after only five shift macros, so local pair checking must account for continuation in the next chunk.
- Some registers are reserved and intentionally expose all-reserved masks, for example `DEVICE_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, `SLOT_STATUS2`, `LINK_CAP_16GT`, and `LINK_CNTL_16GT`. Consumers should not infer safe write behavior solely from a full-width mask.
- Error-status fields may be write-1-to-clear, sticky, or interrupt-coupled in hardware. The header does not encode access type, side effects, or clearing protocol.
- Per-lane repeated blocks for equalization and margining are mechanically similar across lanes 0-15. Copy/paste or generator drift can create subtle lane-number mismatches that are hard to detect by type checking.
- Cross-speed ESM capability bitmaps encode data-rate support in dense bit positions. Treating these as ordinary scalar values instead of capability bitsets would be wrong.
- The range crosses from `BIFPLR0_1` to `BIFPLR1_1` at line 111541. Tools grouping a chunk by one prefix must handle the address-block transition.
- Numeric masks use C integer constants with `L` suffixes. Mechanical conversion to signed narrower types can break fields above bit 31 or full-width masks such as `0xFFFFFFFFL`.

## Unresolved Cross-Chunk References

- The previous chunk contains the tail of `BIFPLR0_1_SLOT_CAP`, which defines slot power-limit and physical-slot fields immediately before this range.
- The next chunk contains the rest of `BIFPLR1_1_DEVICE_CNTL`, including remaining shift fields and the mask definitions for the same register.
- Register offsets, base addresses, and address-space selectors are outside this chunk; this report only covers masks and shifts.
- Access semantics such as read-only, write-clear, sticky status, reset values, and firmware ownership are not present in this generated mask header.
- The consuming AMDGPU/NBIO code paths that decide when to program hotplug, AER, DPC, ACS, L1 substates, link equalization, CCIX/ESM, or bridge windows are outside this line range.
- The source database or generator that produced `nbio_7_2_0_sh_mask.h` is not visible here, so the authoritative reason for reserved fields and repeated lane/capability layouts remains external.
