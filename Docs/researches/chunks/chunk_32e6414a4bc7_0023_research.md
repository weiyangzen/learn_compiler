# Chunk Research: chunk_32e6414a4bc7_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

Line range: 54220-56637

## Scope

This chunk is a generated AMD NBIO 2.3 ASIC register shift/mask header fragment. It contains C preprocessor constants only. There are no functions, structs, enums, executable statements, includes, conditionals, storage objects, or local helper APIs in this range.

The visible API is the macro namespace used by AMDGPU NBIO/PCIe register access code:

- `REGISTER__FIELD__SHIFT` gives the bit position for a field.
- `REGISTER__FIELD_MASK` gives the already-positioned field mask.

The chunk starts inside `PCIE_LC_BEST_EQ_SETTINGS`; the register comment and `LC_BEST_PRESET__SHIFT` are before the requested line range, while this chunk contains the remaining shifts and all visible masks for that register. It ends inside `BIF_CFG_DEV0_SWDS0_LINK_STATUS`; the later masks for negotiated width, training, slot clock, data link active, and bandwidth status continue after the requested range.

## APIs And Register Groups

The chunk first finishes and extends the PCIe link-controller field map from the preceding chunk:

- Equalization and training controls: `PCIE_LC_BEST_EQ_SETTINGS`, `PCIE_LC_FORCE_EQ_REQ_COEFF`, `PCIE_LC_FORCE_COEFF2`, `PCIE_LC_FORCE_EQ_REQ_COEFF2`.
- Link controller policy and status: `PCIE_LC_CNTL6` through `PCIE_LC_CNTL12`, `PCIE_LINK_MANAGEMENT_STATUS`, `PCIE_LINK_MANAGEMENT_MASK`, `PCIE_LINK_MANAGEMENT_CNTL`, `PCIE_LC_STATUS1`, `PCIE_LC_STATUS2`, and `PCIE_LC_STATE6` through `PCIE_LC_STATE11`.
- Strap/configuration surfaces: `PCIEP_STRAP_LC`, `PSWUSP0_PCIEP_STRAP_MISC`, `PCIEP_STRAP_LC2`, `PCIE_STRAP_F0`, `PCIE_STRAP_MISC`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_PI`, and `PCIE_STRAP_I2C_BD`.
- L1 substate and power-management fields: `PCIE_LC_L1_PM_SUBSTATE`, `PCIE_LC_L1_PM_SUBSTATE2`, `PCIE_LC_PM_CNTL`, `CPM_CONTROL`, `CPM_SPLIT_CONTROL`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, `LC_CPM_CONTROL_0`, and `LC_CPM_CONTROL_1`.
- Save/restore and port ordering: `PCIE_LC_PORT_ORDER`, `PCIE_LC_PORT_ORDER_CNTL`, `PCIE_LC_SAVE_RESTORE_1`, and `PCIE_LC_SAVE_RESTORE_2`.
- Debug, margining, and low-level link facilities: `PCIE_LC_DEBUG_CNTL`, `PCIE_RXMARGIN_CONTROL_CAPABILITIES`, `PCIE_RXMARGIN_1_SETTINGS`, `PCIE_RXMARGIN_2_SETTINGS`, `PCIE_PRESENCE_DETECT_SELECT`, and `PCIEP_BCH_ECC_CNTL`.

At line 54722, the chunk enters `addressBlock: nbio_pcie0_pciedir`. Visible register definitions in this block include:

- PCIe core control and configuration: `PCIE_RESERVED`, `PCIE_SCRATCH`, `PCIE_CNTL`, `PCIE_CONFIG_CNTL`, `PCIE_DEBUG_CNTL`, `PCIE_CNTL2`, `PCIE_RX_CNTL2`, `PCIE_CFG_CNTL`, `PCIE_BUS_CNTL`, and `PCIE_CI_CNTL`.
- Transaction, tracking, and status registers: `PCIE_RX_NUM_NAK`, `PCIE_RX_NUM_NAK_GENERATED`, `PCIE_TX_TRACKING_ADDR_LO`, `PCIE_TX_TRACKING_ADDR_HI`, `PCIE_TX_TRACKING_CTRL_STATUS`, `PCIE_BW_BY_UNITID`, `PCIE_TX_STATUS`, `PCIE_WPR_CNTL`, and RX/TX last-TLP registers.
- Attribute and SDP controls: `PCIE_TX_F0_ATTR_CNTL`, `PCIE_TX_SWUS_ATTR_CNTL`, `PCIE_RX_AD`, `PCIE_SDP_CTRL`, and `PCIE_SDP_SWUS_SLV_ATTR_CTRL`.
- Performance counters: `PCIE_PERF_COUNT_CNTL`, repeated TXCLK/SCLK counter select and count registers, and LC/CI performance event port-select registers.
- Host interface aperture fields: `PCIE_HIP_REG0` through `PCIE_HIP_REG8`.
- PRBS test surfaces: `PCIE_PRBS_CLR`, `PCIE_PRBS_STATUS1`, `PCIE_PRBS_STATUS2`, `PCIE_PRBS_FREERUN`, `PCIE_PRBS_MISC`, `PCIE_PRBS_USER_PATTERN`, low/high bit counters, and `PCIE_PRBS_ERRCNT_0` through `PCIE_PRBS_ERRCNT_15`.
- Software reset controls: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_0`, `SWRST_COMMAND_1`, `SWRST_CONTROL_0` through `SWRST_CONTROL_6`, `SWRST_EP_COMMAND_0`, and `SWRST_EP_CONTROL_0`.
- Aperture, link-count, SMU interrupt, and clock/power controls: `SMN_APERTURE_ID_A`, `SMN_APERTURE_ID_B`, `LNCNT_CONTROL`, `LNCNT_QUAN_THRD`, `LNCNT_WEIGHT`, and `SMU_INT_PIN_SHARING_PORT_INDICATOR`.

At line 56273, the chunk enters `addressBlock: nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`. This second block defines PCI configuration-space field masks for `BIF_CFG_DEV0_SWDS0_*` registers:

- Device identity and class fields: vendor ID, device ID, revision ID, programming interface, subclass, base class, cache-line size, latency, header, and BIST.
- Command/status and bridge aperture fields: command bits, status bits, BARs, bus numbering, I/O base/limit, memory base/limit, prefetchable memory base/limit and upper halves, capability pointer, ROM BAR, interrupt line/pin, and bridge control.
- Power-management and PCIe capability fields: PMI capability list, PMI capability, PMI status/control, PCIe capability list, PCIe capability header, device capability, device control, device status, link capability, link control, and the first part of link status.

## Control Flow

There is no C control flow. The only ordering is generated register-map ordering:

1. Continue link-controller equalization and link-management masks from the preceding range.
2. Define the remainder of the PCIe link-controller, strap, L1 substate, save/restore, and debug/margining fields.
3. Switch to the `nbio_pcie0_pciedir` address block and define PCIe core, performance, PRBS, reset, power-management, and debug field masks.
4. Switch to the `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp` address block and define PCI-compatible configuration-space field masks through part of link status.

Runtime sequencing is external. Driver code elsewhere uses these constants with register offset macros and MMIO helper macros to read fields, compose write values, perform read-modify-write operations, poll status, clear events, mask interrupts, or program hardware policy.

## State Model

This chunk does not store software state. It describes hardware register state that can be read or written by consumers:

- PCIe equalization, receiver recovery, SRIS/SRNS behavior, lane reversal, ESM/link-management status, bandwidth hints, equalization requests, and link power state.
- Strap-derived feature and capability state, including PCIe generation support, clock power management, error reporting, atomics, SR-IOV, MSI, BAR exposure, LTR/OBFF, CCIX-related fields, margining, and compliance behavior.
- PCIe packet/accounting state, including NAK counts, tracking addresses/status, last TLP captures, attribute overrides, SDP routing/attributes, and per-clock-domain performance counters.
- PRBS test state, including enable/mode, checker status, lock/error status, bit counters, and per-lane error counters.
- Software reset state for link, port, BIF, AXI, PHY, config, CPM, sticky, and endpoint reset controls.
- Clock and power-management state for dynamic gates, L1/L1.1/L1.2 power gates, idle indicators, port gate enables, power-gate hysteresis, and firmware power-gate exit controls.
- PCI configuration-space state for the downstream-switch device/function, including command/status bits, bridge windows, power-management capability/status, PCIe device capability/control/status, and link capability/control/status.

Several groups pair value fields with enable or mask fields. Examples include link-management interrupt masks, strap enables, reset command/control bits, PRBS clear/status fields, and power-gating enable/latency fields. The header only provides layout; write-one-to-clear behavior, reset defaults, and safe programming sequences are not visible here.

## Dependencies

Visible and inferred dependencies:

- Matching register address macros are expected in companion NBIO 2.3 offset headers or earlier/later sections of the same generated register corpus. This chunk alone defines only field positions and masks, not MMIO addresses.
- AMDGPU/NBIO/PCIe code must include the ASIC-specific header that matches the active hardware generation. The macro names are global after preprocessing and are not type-checked.
- Register access helpers elsewhere are responsible for shifting values, applying masks, preserving reserved bits, polling status, and sequencing side-effecting writes.
- Hardware documentation or the generator database is the source of truth for semantics such as read-only bits, write-one-to-clear status, sticky reset bits, strap sampling time, and power/link training ordering.
- The `BIF_CFG_DEV0_SWDS0_*` fields mirror PCI/PCIe configuration-space concepts, so consumers also depend on PCIe architectural rules for command/status, bridge windows, PM capabilities, and link capability/control/status fields.

## Risks And Invariants

- Boundary risk at the start: line 54220 begins after the first `PCIE_LC_BEST_EQ_SETTINGS` shift field and after the register marker. A merged report needs the previous chunk for the full definition.
- Boundary risk at the end: line 56637 stops before the remaining `BIF_CFG_DEV0_SWDS0_LINK_STATUS` masks. A reader should not treat link status as fully covered by this chunk.
- Shift and mask pairs must remain synchronized. A stale shift or stale mask compiles cleanly but targets the wrong hardware bits.
- Offset and mask headers must match. Applying these NBIO 2.3 masks to a different ASIC generation or different address block can silently corrupt unrelated fields.
- Many registers expose reset, link training, equalization, power-gating, and strap controls. Incorrect writes can affect PCIe link bring-up, negotiated speed/width, low-power entry/exit, reset sequencing, or device enumeration.
- Status, mask, and clear-style fields have similar names. Confusing link-management status with mask fields, or reset command fields with reset-control enables, can lose events or leave hardware stuck in reset or forced modes.
- PRBS and debug fields are suitable for diagnostics but can interfere with normal link operation if enabled on a live path.
- Reserved or unspecified bits are not semantically explained here. Read-modify-write users should preserve bits that are not intentionally controlled.
- The PCI configuration-space fields are narrow 16-bit or packed 32-bit layouts in many places. Width mismatches in consumers can affect adjacent fields such as command/status, bridge windows, PM status/control, or PCIe link control.

## Unresolved Cross-Chunk References

- The beginning of `PCIE_LC_BEST_EQ_SETTINGS`, including its comment marker and `LC_BEST_PRESET__SHIFT`, is immediately before line 54220.
- Earlier `PCIE_LC_CNTL*` and equalization registers before `PCIE_LC_BEST_EQ_SETTINGS` are outside this range and are needed to understand the full link-controller sequence.
- The `nbio_pcie0_pciedir` address block starts in this chunk but surrounding offset definitions, address constants, and previous address blocks are outside the range.
- The `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp` block continues after line 56637 with the remainder of `BIF_CFG_DEV0_SWDS0_LINK_STATUS`, then slot capability/control/status and later PCIe capability registers.
- File-level license text, include guards, generator provenance, final `#endif`, and any include dependencies are outside the requested range.
- Actual callers, access sequencing, locking, polling delays, interrupt side effects, and reset/power/link-training protocols must be recovered from consumer driver code and hardware documentation.
