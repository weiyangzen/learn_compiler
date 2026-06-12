# Chunk Research: chunk_83a83223358f_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 101891-104197

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 register bitfield header. It contains C preprocessor `#define` constants for PCIe/NBIO BIF port field shifts and masks, first finishing part of the `BIFP0_1` address block and then starting the `nbio_pcie1_bifp1_pciedir_p` address block.

The range is data-only header content. It defines no functions, structs, enums, inline helpers, executable statements, or include guards. The first visible lines are the tail of `BIFP0_1_PCIEP_ERROR_INJECT_TRANSACTION`, and the final visible line stops one mask before the end of `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5`.

## APIs And Data Defined

- The public API surface is generated bitfield macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range contains 2,189 visible `#define` lines: 1,091 shift macros and 1,098 mask macros across 116 visible register names.
- `SHIFT` values are bit positions, generally expressed as small hexadecimal constants such as `0x0`, `0x10`, or `0x1f`.
- `MASK` values are 32-bit bit ranges with an `L` suffix, such as `0x00000003L`, `0xFFFF0000L`, and `0x80000000L`.
- The `BIFP0_1` portion covers PCIe link-control, equalization, power-management, transmit, flow-control, strap, error-injection, NAK, and credit-related fields.
- The `BIFP1_1` portion begins after the `// addressBlock: nbio_pcie1_bifp1_pciedir_p` marker and covers the same style of PCIe/NBIO fields for another BIF port, including port control, requester ID, lane status, error control, RX controls, RX credit allocation, error injection, link-control, strap, and L1 PM substate fields.

Major visible register families include:

- Error and status controls: `PCIEP_ERROR_INJECT_TRANSACTION`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIE_ERR_CNTL`, `PCIEP_NAK_COUNTER`, `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, and `PCIE_TX_CREDITS_STATUS`.
- Link control and training: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_SPEED_CNTL2`, `PCIE_LC_BW_CHANGE_CNTL`, and `PCIE_LC_STATE0` through `PCIE_LC_STATE5`.
- Link equalization and recovery: `PCIE_LC_CNTL3` through `PCIE_LC_CNTL12`, `PCIE_LC_FORCE_COEFF*`, `PCIE_LC_FORCE_EQ_REQ_COEFF*`, `PCIE_LC_BEST_EQ_SETTINGS`, and `PCIE_LC_LINK_MANAGEMENT_MASK`.
- Power-management and straps: `PCIE_LC_L1_PM_SUBSTATE*`, `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, `PCIEP_STRAP_LC2`, and `PCIEP_BCH_ECC_CNTL` for the `BIFP0_1` block.
- TX/RX flow control and credits: `PCIE_TX_ACK_LATENCY_LIMIT`, `PCIE_TX_CREDITS_*`, `PCIE_FC_*`, `PCIE_RX_CNTL`, `PCIE_RX_CNTL3`, and `PCIE_RX_CREDITS_ALLOCATED_*`.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by C code that reads, writes, or updates NBIO/PCIe MMIO registers.

Typical consuming flow is:

1. NBIO code includes `nbio_7_7_0_sh_mask.h` together with matching offset/base headers.
2. Register access helpers select a register offset from the matching offset header.
3. Field helpers combine the visible `SHIFT` and `MASK` macros to extract, set, clear, or update individual bitfields.
4. The resulting value is written to hardware, or a read value is decoded back into field state.

This chunk can affect runtime behavior only indirectly. A wrong field shift or mask would make consumers program or decode the wrong hardware bits, which can alter PCIe link training, speed changes, equalization, L1 substates, credit accounting, RX/TX error behavior, and link-management events.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for NBIO PCIe BIF ports.
- Field families indicate state for PCIe link speed and width, LTSSM history, NAK and replay counters, advertised and allocated flow-control credits, RX/TX error handling, equalization presets and coefficients, SRIS/retimer handling, L1 PM substate timing, straps, and link-management interrupt masks.
- `BIFP0_1` and `BIFP1_1` macros are separate names with largely repeated field layouts. Consumers must use the prefix that matches the port/register offset being accessed.
- Some visible fields are control bits that may initiate actions when written, for example reset, reconfiguration, speed-change, recovery, loopback/equalization, clear-counter, or event-mask fields. The side effects are in hardware and in caller code, not in this header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes this header in this source tree.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, is required to map these field definitions to concrete register addresses.
- Register access depends on AMDGPU NBIO/MMIO helper code outside this chunk, typically using read/modify/write helpers that apply masks and shifts.
- Correct interpretation also depends on the NBIO 7.7.0 ASIC register specification or generator that produced this header.
- Adjacent generated NBIO headers for other ASIC versions may have similar names and layouts, but these constants are specific to `nbio_7_7_0`.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. Editing a numeric shift or mask can silently corrupt PCIe/NBIO hardware programming.
- `SHIFT` and `MASK` macros for each field must remain paired. A shift that does not match its mask width or low bit would break extraction and update helpers.
- Token-pasting and register-list consumers require exact macro names. Renaming a field or changing `BIFP0_1`/`BIFP1_1` prefixes can break compilation or redirect access to the wrong symbolic field.
- Repeated `BIFP0_1` and `BIFP1_1` register layouts are intentional. A duplicate-field detector must distinguish repeated per-port definitions from accidental duplicate macros.
- Several registers contain action or override bits for link reset, link speed change, equalization, recovery, L1 powerdown, and error injection. Misprogramming these fields can cause link instability or device-visible PCIe errors.
- Full-width masks such as `0xFFFFFFFFL` in L1 PM substate address fields must be preserved as unsigned-style bit masks; signed interpretation or width truncation would be risky on nonstandard tooling.
- This chunk is not a standalone syntactic unit of the generated header because it starts and ends in the middle of register macro groups.

## Unresolved Cross-Chunk References

- Lines before 101891 contain the beginning of `BIFP0_1_PCIEP_ERROR_INJECT_TRANSACTION`, including earlier transaction-error shift fields and the preceding physical-error injection register.
- Line 104198, just outside this range, contains `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5__LC_IGNORE_ALL_RX_ELEC_IDLE_IN_L1SS_MASK`, completing the field whose shift is visible at line 104194.
- Lines after 104197 continue with `BIFP1_1_PCIEP_BCH_ECC_CNTL`, `BIFP1_1_PCIE_LC_CNTL8`, and later `BIFP1_1` link-control/equalization fields, so the `BIFP1_1` address block is incomplete here.
- The matching register offsets and base indexes are outside this chunk in `nbio_7_7_0_offset.h`; absolute MMIO addresses cannot be resolved from this range alone.
- The runtime code paths that decide when to apply these masks, including ASIC initialization, PCIe link management, error handling, and power-management policy, are outside this generated header.
