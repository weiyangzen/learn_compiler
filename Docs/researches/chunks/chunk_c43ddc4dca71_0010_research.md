# Chunk Research: chunk_c43ddc4dca71_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 21942-24308

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register offset header. It contains C preprocessor constants only: register-address macros and matching `_BASE_IDX` macros. There are no functions, structs, inline helpers, branches, loops, or runtime side effects in this line range.

The visible public API pattern is:

- `reg<REGISTER_NAME>`: register offset/address token consumed by AMDGPU register access macros.
- `reg<REGISTER_NAME>_BASE_IDX`: address-space/base-index selector for the same register. Every visible `_BASE_IDX` in this chunk is `5`.

Several names intentionally alias the same dword address because they represent different fields or PCI configuration subregisters within the same 32-bit config-space register, for example `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, and `DPC_CAP_LIST`/`DPC_CNTL`.

## Address Blocks and APIs

### Tail of `nbio_pcie0_bifplr0_cfgdecp`, lines 21942-22045

The chunk begins in the middle of the `BIFPLR0_2` PCIe root-port configuration block. Earlier standard config and capability macros for this port are outside the line range. The visible tail covers:

- PCIe multicast capability/control and address/receive/block/overlay BAR registers: `PCIE_MC_*`.
- L1 PM substate capability and control registers: `PCIE_L1_PM_SUB_*`.
- Downstream Port Containment registers: `PCIE_DPC_*`.
- Root Port PIO status, masks, severity, sys-error, exception, header log, and prefix log registers: `PCIE_RP_PIO_*`.
- ESM capability/header/status/control/capability registers: `PCIE_ESM_*`.
- High-speed link capability/control/status registers for 16 GT/s and 32 GT/s: `LINK_*_16GT`, `LINK_*_32GT`.

### `nbio_pcie0_bifplr1_cfgdecp` through `nbio_pcie0_bifplr4_cfgdecp`, lines 22048-23429

Four complete, repeated PCIe0 BIFPLR bridge/root-port config blocks are visible:

- `BIFPLR1_2`, base address `0xfffe0000a000`.
- `BIFPLR2_2`, base address `0xfffe0000b000`.
- `BIFPLR3_2`, base address `0xfffe0000c000`.
- `BIFPLR4_2`, base address `0xfffe0000d000`.

Each block exposes the same family of PCI/PCIe configuration offsets:

- Standard PCI bridge header registers: identity/class fields, `COMMAND`, `STATUS`, cache/latency/header/BIST, bus-number and window registers, interrupt line/pin, and bridge control.
- Power-management, PCIe, MSI, SSID, MSI-map, vendor-specific, and virtual-channel capability registers.
- PCIe device/link/slot/root capability, control, and status registers, including v2 device/link/slot registers.
- AER-related registers: uncorrectable/correctable status and masks, severity, advanced error control, header/TLP prefix logs, root error command/status, and error source ID.
- Device serial number, secondary enhanced capability, lane error status, link control 3, per-lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substate, DPC, Root Port PIO, ESM, and 16/32 GT/s link registers.

The addresses advance by the same offset pattern for each BIFPLR instance, while the macro prefix changes from `regBIFPLR1_2_` through `regBIFPLR4_2_`.

### Compact `nbio_pcie1_bifplr0_cfgdecp` through `nbio_pcie1_bifplr4_cfgdecp`, lines 23432-23609

Five smaller PCIe1 BIFPLR blocks are visible:

- `BIFPLR0_3`, base address `0xfffe00011000`.
- `BIFPLR1_3`, base address `0xfffe00012000`.
- `BIFPLR2_3`, base address `0xfffe00013000`.
- `BIFPLR3_3`, base address `0xfffe00014000`.
- `BIFPLR4_3`, base address `0xfffe00015000`.

Unlike the PCIe0 BIFPLR blocks above, these compact blocks expose only a subset of bridge/window and slot/SSID macros:

- `SUB_BUS_NUMBER_LATENCY`.
- `IO_BASE_LIMIT`, `IO_BASE_LIMIT_HI`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, `PREF_BASE_UPPER`, and `PREF_LIMIT_UPPER`.
- `SECONDARY_STATUS`.
- `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, and their v2 forms.
- `SSID_CAP_LIST` and `SSID_CAP`.

### `nbio_pcie1_bifplr5_cfgdecp`, lines 23612-24161

The `BIFPLR5_1` block at base address `0xfffe00016000` is a larger PCIe1 root-port/config block. It includes the standard PCI/PCIe bridge, MSI, SSID, vendor-specific, virtual-channel, AER, device serial, secondary capability, lane error, link control 3, per-lane equalization, ACS, multicast, L1 PM substate, DPC, Root Port PIO, ESM, and 16/32 GT/s families seen in the PCIe0 BIFPLR blocks.

It also adds newer or wider link-feature macros not present in every earlier visible block:

- Data Link Feature capability/status: `PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, and `DATA_LINK_FEATURE_STATUS`.
- CCIX capability and ESM/transaction registers: `PCIE_CCIX_*` and `PCIE_CCIX_TRANS_*`.
- PCIe margining and PHY 16 GT/s capability registers: `PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_*`, `LANE_*_MARGINING_*`, `PCIE_PHY_16GT_ENH_CAP_LIST`, `LANE_*_EQUALIZATION_CNTL_16GT`, and parity mismatch status registers.
- ESM lane equalization controls for 20 GT/s and 25 GT/s across lanes 0-15.

### Start of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, lines 24164-24308

The chunk ends in the opening portion of the `BIF_CFG_DEV0_RC1` root-complex config block at base address `0xfffe00041000`. Visible macros cover:

- Standard PCI identity, command/status, revision/class, cache/latency/header/BIST, BARs, bus and window registers, ROM base, interrupt, and bridge-control registers.
- PM, PCIe, device/link/slot/root capability/control/status registers, including v2 forms.
- MSI address/data registers, SSID, MSI-map, vendor-specific, and the beginning of virtual-channel capability registers.

The last visible line defines `regBIF_CFG_DEV0_RC1_PCIE_PORT_VC_CAP_REG1`; its `_BASE_IDX` pair and following virtual-channel resource registers continue after this chunk.

## Control Flow and State

There is no software control flow in this chunk. Inclusion is passive: C translation units include the header and then use the macros in external register access paths.

The represented state is hardware PCIe/NBIO configuration state, including:

- PCI bridge enumeration state: bus numbers, memory and I/O windows, bridge control, interrupt routing, BAR/ROM fields.
- PCIe capability state: device/link/slot/root capabilities, controls, statuses, lane equalization, link speeds, and link feature registers.
- Error and recovery state: AER status/mask/severity/log registers, DPC registers, Root Port PIO diagnostics, parity mismatch status, and ESM status/control.
- Isolation/routing capability state: ACS, multicast, virtual channel, vendor-specific, SSID, MSI/MSI-map, CCIX, and margining/PHY capability registers.

Because this is an offset header, read/write semantics are not encoded here. Call sites must know from hardware documentation and AMDGPU sequencing whether a register is read-only, write-one-to-clear, sticky, destructive on read, or requires special link/power-state ordering.

## Dependencies

- The header depends on the C preprocessor and the outer include guard, copyright, and generated-file context defined outside this chunk.
- It is paired with related NBIO 7.7.0 headers, especially mask/shift headers, when callers need field extraction or packing rather than only register addresses.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h`; runtime access is mediated by AMDGPU register helpers and NBIO/IP-version logic outside this chunk.
- The comments name generated address blocks and base addresses. Those comments are the only visible binding between macro groups and hardware blocks in this range.
- The repeated register layouts depend on PCI/PCIe configuration-space conventions, but this header does not include PCI definitions or validate capability-chain ordering.

## Risks

- This is generated hardware contract data. Manual edits can compile cleanly while breaking MMIO/config-space access to NBIO registers.
- The macro values are large address tokens such as `0x3fff7bfc2800`; consumers must use the existing AMDGPU register access macros and types rather than truncating to small integer widths.
- Multiple symbolic registers share the same address by design. Deduplication tools or naive parsers could incorrectly collapse semantic aliases and lose field-level meaning.
- The `_BASE_IDX` value is uniformly `5` in this chunk. Copying these macros into a different base-index context without the generated access model would address the wrong register aperture.
- Compact PCIe1 BIFPLR0-4 blocks expose only a subset of the broader root-port capability set. Code that assumes all BIFPLR instances have identical macro coverage may fail to compile or select the wrong instance.
- Error, DPC, PIO, ESM, CCIX, margining, and PHY/link-training registers are hardware-sensitive. Writes may affect link stability, error reporting, containment, or recovery behavior and require sequencing not described by this header.

## Unresolved Cross-Chunk References

- The beginning of the `BIFPLR0_2` block is before line 21942; this chunk starts at `regBIFPLR0_2_PCIE_MC_CAP`, so earlier standard config, AER, lane, and ACS macros for the same port are outside this report.
- The `BIF_CFG_DEV0_RC1` block continues after line 24308. At minimum, `regBIF_CFG_DEV0_RC1_PCIE_PORT_VC_CAP_REG1_BASE_IDX` and subsequent virtual-channel/resource/AER capabilities are outside this chunk.
- The file-level include guard, generated provenance, and earlier/later NBIO address blocks are outside this range.
- Field masks and shifts for these offsets live in corresponding generated mask headers or other chunks, not here.
- Runtime consumers and access sequencing are in AMDGPU/NBIO source files outside this generated offset chunk.
